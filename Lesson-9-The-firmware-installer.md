## 1. The big picture

Updating firmware is the one job where a bug can turn the device into a brick. The firmware cannot simply overwrite itself while it runs: it executes straight out of flash (XIP, Lesson 1), so erasing the sector you are executing from crashes you mid-instruction. Every design decision in this lesson follows from two rules:

1. **Whatever runs while the app area is being rewritten must live entirely in RAM.**
2. **At every instant, a power cut must leave the device in a state that can still boot into something able to finish the job.**

FM1-GM solves this with a two-step dance and three cooperating pieces of code.

| Piece | Where it runs | File | Job |
| --- | --- | --- | --- |
| The installer | Your PC or the browser | `tools/fm1_install.py`, `web/fm1ota.js` | Holds the package and answers the device's read requests. It never pushes anything. |
| The OTA entry | Inside the normal firmware | `firmware/src/ota.c` + glue in `main.c` | Step 1: checks the package, copies the small update loader into a spare flash area, and asks the chip's boot code to run it. |
| The update loader | RAM, after a reset | `firmware/loader/*` | Step 2: reads the whole package and rewrites the app area, then resets into the new firmware. |

The chip's own first-stage boot code, the **SPL**, is the fourth actor. It is JieLi's code, it lives in the first 16 KiB of flash (the "head"), and FM1-GM never rewrites it. The SPL already knows how to run an update loader if it finds an **update record** (called `UPDATA_PARM`) in RAM or flash. FM1-GM reuses that mechanism rather than inventing its own.

The flow, end to end:

```
PC                         FM1-GM firmware (ota.c)            SPL           update loader (RAM)
|-- handshake (cmd 0x11) -->|
|<- identity "FM-1_600" ----|
|-- F0 22 24 35 7F F7 ----->|  usb.ota_req = 1
|<- read 0..511 (cmd 0x30) -|  step 1: UFW header
|-- data ------------------>|
|<- read loader ...         |  stage loader at 0xE0000
|<- read 0xE0000000 --------|  "may I commit?"
|-- "success" ------------->|  write UPDATA_PARM, core reset
                                                   --> sees record,
                                                       loads loader --> USB as "ota-FM-1_900"
|-- handshake ------------------------------------------------------------>|
|-- F0 22 24 35 7F F7 ---------------------------------------------------->|
|<- read 4 KiB sector by sector -------------------------------------------|  write app area
|<- read 0xF0000000 -------------------------------------------------------|
|-- "success" ------------------------------------------------------------>|  clear record, reset
                                                   --> boots new app
|-- handshake -> "FM-1_600" (check the identity) ...
```

Three things are worth noticing before we go into detail.

**The device pulls, the host serves.** Every data transfer is a *read request from the device*, answered by the host. The device decides what to read, in what order, how big, and when to retry. This keeps all the logic, and all the safety decisions, on the side that knows the flash layout. The host is a dumb file server with a timeout. That is why the Python installer and the JavaScript installer can be 500-line, line-for-line twins: they contain almost no policy.

**Nothing is committed until the host says so.** Both steps finish with a read of a magic address (`0xE0000000` in step 1, `0xF0000000` in step 2). The host answers it with the bytes `"success\0"`. Until then the device only writes into areas that are safe to throw away.

**Much of this is inherited.** The comments say "Felucca" everywhere. Felucca is the open firmware that FM1-GM (and sibling projects X0X and OMNI) are built on, and the update path is its code, used unchanged (`build.py`: "loader/ota.bin (update loader, Felucca's, unchanged)"). The protocol itself, called M-UPGRADE, is the stock FM-1 firmware's updater protocol, which Felucca speaks so that the vendor's tools and the web installer both work.

I checked the numbers in this lesson against the package that ships in the repo, `web/fm1gm.fwsc`: 609,661 bytes, identity `FM-1_600`, with a 602,112-byte `flash.bin` and a 6,505-byte `ota.bin`. I also built and ran `tests/ota_test.c` and `tests/ldr_test.c` against it, and both pass.

## 2. The package: what `build.py` produces

A `.fwsc` file is built in four layers, like an onion. From the outside in:

```
fm1gm.fwsc (609,661 B)
└─ identity markers: 1 byte after each of the first 20 blocks of 47 bytes
   └─ logical image (609,641 B): what the device actually reads
      ├─ 0x000  UFW header, 64 B          (ENC-scrambled, CRC16)
      ├─ 0x040  entry list, 0x50 B each   (ENC-scrambled, CRC16)
      ├─ 0x400  flash.bin  602,112 B = 0x93000  (a raw flash image)
      │         ├─ [0x0000, 0x4000)  head: flash header, JLFS entries, SPL, isd_config
      │         └─ [0x4000, 0x93000) app area, SFC-encrypted with the chip key
      └─ 0x93400 ota.bin   6,505 B   (the update loader, LZ4-compressed)
```

### Layer 1: the identity markers

The stock vendor tools identify a package by a string hidden in the file: after each of the first 20 blocks of 47 bytes there is one extra byte. Byte `i` encodes character `i` as `ch + i + 1`; the value `0x7D` means "no character". `fm1pkg_make.ufw()` inserts them, and `product_of()` in both installers reads them back:

```python
"".join(chr((m - i - 1) & 0xFF) for i in range(BLOCKS) if (m := raw[i * BLK + KEEP]) != 0x7D)
```

The **logical image** is the file with those 20 bytes removed. Every address in the protocol is an offset into the logical image, never into the file. Both installers convert once at load time (`logical_image()`), and the tests do the same (`ota_test.c` copies 47 of every 48 bytes for the first 20 blocks). That is an easy thing to get wrong if you write your own installer: off by up to 20 bytes, everything fails CRC checks.

The identity is also how versions are named. `build.py --release 0.9.8` produces `FM-1_6000908`: "FM-1" is the model the tools match on, "6" marks FM1-GM (X0X is 9, OMNI is 8), and then two digits each for major, minor and patch.

### Layer 2: the UFW header and entry list

This is JieLi's container format. The 64-byte header holds a CRC16 of itself (offset 0), a CRC16 of the entry list (offset 2), the total length (4), the number of entries (8), and the chip name `AC791N` (16). Each entry is 0x50 bytes: type, index, CRC16 of the file's data, offset, length, and a name at 0x40. FM1-GM's packages have exactly two entries; I decoded the real one:

| type | name | offset | length |
| --- | --- | --- | --- |
| 0 | `flash.bin` | 0x400 | 0x93000 |
| 100 | `ota.bin` | 0x93400 | 6,505 |

The header and entries are scrambled with JieLi's **ENC** cipher, `ota_jl_enc()` in C and `enc()` in Python:

```c
while (n--) {
    *p++ ^= (uint8_t)k;
    k = ((k << 1) ^ (k & 0x8000u ? 0x1021u : 0u)) & 0xFFFFu;
}
```

That is a 16-bit shift register (the same feedback polynomial as the CRC) generating a keystream that is XORed onto the data. XOR with a keystream is its own inverse, so the same function encrypts and decrypts. It is obfuscation, not security: the key is a constant (`0xFFFF`). Treat it as part of the file format.

Every checksum in the format is **CRC16 with polynomial 0x1021 and initial value 0** (the variant often called CRC-16/XMODEM). The C side computes it bit by bit (`ota_crc16`), which is small and fast enough for a few KiB. `fm1pkg_make.py` uses a 256-entry table, which is the usual speed trick for large inputs. `build.py` has its own bitwise copy. They must all agree, and a good exercise is to prove that to yourself on a few bytes.

### Layer 3: `flash.bin`, a raw flash image

`flash_image()` builds the first 0x93000 bytes of flash exactly as they should end up on the chip:

- **The head, \[0, 0x4000).** A flash header, a JLFS directory (`uboot.boot`, `isd_config.ini`, `app_dir_head`, `key_mac`), the SPL itself (copied from JieLi's SDK, which is why the full build needs `AC79_SDK`), and the `isd_config` blob. The update loader never writes this region. It is there so that the official vendor loader, which writes everything, gets a correct head.
- **The app area, \[0x4000, 0x93000).** An `app_area_head` directory, then `app.bin` (the firmware from Lesson 1, at most `APP_SLOT` = 0x8DFBC bytes), then the SDK's `cfg_tool.bin` and some region descriptors the SPL expects.

The app area is encrypted with the **SFC** cipher and the **chip key** (`0x980F` for the FM-1). SFC is ENC applied to each 32-byte block separately, with the key mixed with the block's address:

```python
enc(buf, off + i, min(size - i, 32), key ^ ((off + i - base) >> 2))
```

Why per block? Because the chip's flash controller decrypts on the fly during XIP. When the CPU fetches an instruction at some random address, the hardware must be able to decrypt that block alone, without the bytes before it. Mixing in the address means that two identical blocks at different places still encrypt differently.

The chip key is not stored directly. It is derived from a 32-byte blob in `isd_config` by a strange little formula (`chipkey_decode`, mirrored in C as `ldr_chip_key`). `key_blob()` works that formula backwards to build a blob that decodes to the wanted key, and then asserts that it does. Writing the inverse of a decoder and checking it with the decoder is a nice pattern to remember.

### Layer 4: `ota.bin`, the wrapped loader

`build.py`'s `ldr_wrap()` packages the loader's RAM image (from Section 4) in the shape the SPL expects:

```
outer JLFS head (32 B): CRC, attr 0x41, length, name "usb_hid_ota.bin"
inner head (32 B):      CRC of the image, image length, load address 0x01C0A800
block 0: [clen u32][dlen u32][LZ4 block]   dlen = 4096
block 1: ...                                 last block shorter
```

LZ4 is a very simple compression format: a stream of tokens, each with "copy N literal bytes" and "copy M bytes from D bytes back". `tools/lz4blk.py` is an 82-line greedy compressor plus a decoder. The decoder exists only so the build can check itself: `ldr_wrap()` decompresses every block and refuses to continue if it does not match. Compression matters because the staging area in flash is only 20 KiB and the SPL decompresses the loader as it loads it.

### The build's self-checks

`build.py` does more than compile. After linking it checks, and fails the build on:

- `_start` not at `0x02000120` (where the SPL jumps), or the image not starting with the expected entry stub;
- any `call` inside `.ram_text` (code that runs while flash is off must not call back into flash);
- any reference to the chip ROM, any soft-double routine (a stray `double` would be slow on a single-precision FPU), an image over the app slot, or RAM over budget;
- `mmio_check()`: a regex scan that every hardware register access lives in `hal/`;
- for the loader: any section placed at `0x02000000` or above, which would be XIP. The loader rewrites flash, so it must not execute from it.

This is a habit worth stealing. The linker will happily produce an image that bricks the device. A hundred lines of Python that reject the dangerous cases before packaging are cheap insurance.

## 3. Step 1: the running firmware stages the loader (`ota.c`)

### The wire format

MIDI SysEx can only carry bytes below 0x80 between `F0` and `F7`. To send arbitrary 8-bit data, M-UPGRADE packs it 7 bits at a time, least significant bits first (`ota_pack7` / `ota_unpack7`). Think of it as pouring bits into an accumulator 8 at a time and draining them 7 at a time. Every 7 input bytes become 8 output bytes.

Inside the packing, every message has the same shape:

```
00 59 | cmd | len (3 bytes, little-endian) | body (len bytes) | ~sum(body)
```

The last byte is the bitwise NOT of the sum of the body bytes, kept to 8 bits. It is a weak checksum, but USB already has a CRC on every packet. This one only guards against frames being mixed up or truncated.

Try decoding the installer's handshake, `HS_QUERY = F0 00 32 45 00 00 00 40 7F F7`. Unpack the eight 7-bit bytes and you get `00 59 11 00 00 00 FF`: command `0x11`, length 0, checksum `~0 = FF`. That is exactly the 7-byte message `ota_service()` waits for (`d == 7u && ota_dec[2] == 0x11`). The reply carries the identity string (`FELUCCA_ID`, `"FM-1_600"`) padded to 27 bytes.

Only three commands exist on the device side:

| Command | Direction | Meaning |
| --- | --- | --- |
| `0x11` | host asks, device answers | handshake: "who are you?" |
| `0x30` | device asks, host answers | read `len` bytes at `addr` of the logical image |
| `F0 22 24 35 7F F7` | host to device | "start the upgrade" (not packed: a fixed 6-byte message) |

A `0x30` request body is `00 | addr (4) | len (2) | 00`. The answer echoes the address and length and then carries the data. `ota_read()` checks every field of the answer against what it asked for, and only then copies the data. Anything else is ignored, which means a late answer to an earlier, timed-out request cannot be mistaken for the current one.

### How a SysEx frame gets from USB to `ota.c`

Recall from Lesson 8 that `usb.c` feeds every SysEx byte to `sysex_byte()` in the TIMER5 interrupt. When it sees `F7` it checks three cases:

1. The 6 bytes equal `UBOOT_KEY`: set `usb.uboot_req`. The main loop then enters the chip's ROM update mode.
2. The 6 bytes are `F0 22 24 35 7F F7`: set `usb.ota_req`.
3. Otherwise the 7-bit bytes collected in `sx_frame` are published with `sx_ready = 1`.

`ota_frame_get()` and `ota_frame_done()` turn that into a **single-slot mailbox** between the interrupt and the main loop. The interrupt fills the slot only while `sx_ready` is 0. The main loop reads it only while `sx_ready` is 1, and sets it back to 0 when done. The `RING_PUBLISH()` compiler barriers stop the compiler from moving the frame reads past the flag write. It is the SPSC ring from Lesson 1 with a ring of size one.

In the main loop (`main_fm1.c`) the order matters: `link_service()` (the song editor, Lesson 10) gets the frame first, then `ota_service()` answers any handshake. When `usb.ota_req` is set, the main loop stops the sequencer, silences all notes, and calls `ota_session()`. It only does this if `flash_ok`, meaning the flash chip's JEDEC ID matched at boot. If the session returns, nothing was committed, so it redraws the UI with `ui_init()` and carries on.

### `ota_stage()`: the checks before anything is written

The numbered steps in the code match the comments, so read it alongside this.

**1. The UFW header.** `ota_ufw()` reads 1 KiB in two 512-byte requests, unscrambles the header, and checks both CRCs and the entry count. It returns the offsets of `flash.bin` and `ota.bin`. Both installers and the loader share this function.

**2. Which loader is this?** It reads the first 512 bytes of `ota.bin` and checks the outer head and the inner head, including that the load address is `0x01C0A800`. Then it decides whether to accept the loader at all. Two kinds are accepted:

- **The official vendor loader**, recognised by its exact CRCs and length (`OTA_LDR_HCRC`, `OTA_LDR_DCRC`, `OTA_LDR_LEN`). This loader rewrites the whole `flash.bin`, *including the head*. So the code first reads the package's first 16 KiB and compares them with the device's own head, 512 bytes at a time. If they differ, it refuses (`-5`). It will not let anyone replace the SPL.
- **Felucca's own loader**, recognised by the string `FELUCCA-LOADER-1`. Here is a neat trick. `crt0_ldr.S` starts with a `goto` over a 16-byte ASCII string. LZ4 always begins a block with literal bytes, stored uncompressed. So the string appears in plain text in the package, at offset 0x48 or just after (32 B outer head + 32 B inner head + 8 B block header = 0x48, plus the token byte). The loop scans 64 bytes from 0x48 for it, without decompressing anything.

**3. Stage the loader.** Erase the five 4 KiB sectors at `0xE0000`. Then copy the loader's body into `0xE0020`, 512 bytes at a time, computing a running CRC16 that must equal the CRC in the outer head. Then **read it back from flash** and compute the CRC again. A write that the chip silently failed would pass the first check but not the second.

The 32-byte head `LOADER.BIN` at `0xE0000` is written **last**, by `ota_stage_head()`. Until that head exists, the area is just bytes with no valid directory entry. This is the commit-record-last rule from Lesson 6 again: write the payload, verify it, and only then write the small thing that makes it valid.

**4. Ask permission.** Read the magic address `0xE0000000`, up to four times. Only the answer `"success\0"` lets the session continue (`-13` otherwise).

### `ota_session()`: the commit

If staging succeeded, `ota_session()` fills in the 112-byte `UPDATA_PARM` record: magic values at offsets 2, 4 and 6, a name at 8, the staged loader's flash address `0xE0000` at 72, and a CRC16 over bytes 2..79 at offset 0. Then:

1. It writes the record to flash at `0xE4F00` (the end of the staging area, 256 bytes below a 4 KiB boundary, which is where the SPL looks) and reads it back to compare.
2. `ota_commit()` (in `main.c`) clears the boot guard, detaches USB, and calls `fm1_enter_update()`. That copies the record to RAM at `0x01C7FD88` and resets the core.

Why write the record twice? The RAM copy is what the SPL checks on a warm reset, and it is fast. The flash copy survives a power cut. If you pull the cable halfway through step 2, the next power-on finds the flash record, and the SPL runs the loader again so the install can resume.

Any failure before the commit calls `ota_unstage()`, which erases the whole staging area, and shows "FAILED" with the error code. The device then carries on running the old firmware as if nothing had happened.

### Timeouts

The device owns the clock. `ota_read()` sends a request, waits up to 5 s for a matching answer, and tries 3 times. On top of that, `ota_deadline` limits the whole session to 2 minutes, so a host that answers just slowly enough to never trip the per-read timeout still cannot hold the device in update mode forever. While waiting, `ota_idle()` feeds the watchdog. Without it, the 8-second hardware watchdog would reset the chip during a long wait.

### Fences around flash

There are two fences that keep step 1 from writing anywhere it should not:

- The hooks in `main.c`: `ota_erase()` and `ota_prog()` refuse anything outside `[0xE0000, 0xE5000)`.
- `FL_RANGE_OK` in `hal/fm1_flash.h`, which the low-level RAM driver checks on every erase and program. For the app it allows only the song store, the globals, and the OTA area.

Both use `FL_IN(off, n, lo, hi)`, which is written carefully to avoid integer overflow. The obvious `off + n <= hi` is wrong when `off + n` wraps around past 2^32, and on a 1 MiB chip that ignores the high address bits, a wrapped address lands at the bottom of flash, on the SPL. So it checks `n <= hi - off` instead, which cannot overflow once `off <= hi` is known.

### Cleaning up, and the boot guard

At every boot, `fm1_main()` calls `ota_boot_cleanup()`. If the staging area or the record is not blank, it erases it. The reasoning in the comment is short and complete: "we are running, so the update finished or never started". Either way the leftovers are useless, and leaving the record would make the SPL run the loader again.

The update path also relies on the **boot guard** (`main_fm1.c`), a small struct in `.noinit` RAM that survives a reset but not a power cut:

- `fm1_cstart()` sets `pending = 1` at every boot. If `pending` was already 1, the previous boot never finished, so `failed` goes up by one.
- After 30 s of normal running, `pending` and `failed` are cleared. Intentional resets (`ota_commit`, `enter_uboot`) clear them too, so they do not count as failures.
- At 2 failed boots, the firmware starts in **safe mode**: no audio, no UI, only USB and a message. A broken firmware that crashes during start-up can still be reinstalled, because `safe_main()` runs the same `ota_service()` / `ota_session()` loop.
- At 4 failed boots, even safe mode is considered broken, and it jumps to the chip's ROM update mode (UBOOT), the last resort that `fm1_rescue.py` uses (Section 5).

### Small inconsistencies to know about

- The header comment of `ota.c` says the hooks come from `felucca.c`. In this repo they are in `main.c` (app) and `firmware/loader/loader.c` (loader).
- The record's name field is set to `"ota-FM-1_015"`, described as "the loader's own USB identity". That is the name the official vendor loader uses. Felucca's loader announces itself as `"ota-FM-1_900"` from its own `FELUCCA_ID`. The installers only check for the `ota-` prefix, so both work.

## 4. Step 2: the update loader (`firmware/loader/`)

After the reset, the SPL finds the record, reads `LOADER.BIN` from `0xE0000`, decompresses it into RAM at `0x01C0A800`, and jumps to its first byte. From here on, nothing of the old firmware runs.

### Four small files

**`crt0_ldr.S`** (16 lines) is the entry point:

```asm
_start:
    goto 1f
    .ascii "FELUCCA-LOADER-1"   /* the marker step 1 looks for */
    .balign 2
1:  cli                         /* interrupts off, for good */
    sp = _stack_top
    ssp = _sstack_top
    call ldr_cstart
    goto .
```

The `goto` jumps over the marker string, so the CPU never tries to execute it as instructions. The core has two stack pointers (`sp` and `ssp`, the normal and the system stack); both get fresh values, because nothing set up by the old firmware can be trusted.

**`loader.ld`** puts *everything* (code, constants, initialised data) into one RAM region of 80 KiB at `0x01C0A800`. The SPL loads the image byte for byte into RAM, so there is no "copy `.data` from flash" step like in the app's `crt0.S`. The stacks are placed far above, clear of the update record at `0x01C7FD88` and the crash record. `build.py` double-checks that no section ended up in the XIP range.

**`loader.c`** is the platform part, built as a single compilation unit, like `main.c`. It sets a handful of defines and then `#include`s the *same* `libc.c`, `usb.c` and `ota.c` that the app uses:

```c
#define FELUCCA_LOADER 1
#define FELUCCA_USB_PID 0x0002          /* "Felucca Update", 1209:0002 */
#define FELUCCA_ID "ota-FM-1_900"      /* hosts look for "ota-" */
#define FL_RANGE_OK(off, n) (FL_IN(off, n, 0x4000u, 0x93000u) || FL_IN(off, n, 0x93000u, 0xFC000u))
```

The last line is the most important one in the file. It redefines the flash driver's fence *before* `fm1_flash.h` is included (the header uses `#ifndef FL_RANGE_OK`). The loader may write the app area and erase update records. It can never touch `[0, 0x4000)`, the head with the SPL, no matter what bug is in the code above it.

The ota.c hooks for step 1 (`ota_erase`, `ota_prog`) are stubbed to return `-1`. The loader never calls them. If a future change accidentally did, it would fail loudly instead of writing.

**`ldr_core.c`** is the portable logic, with no hardware access at all. That is why `tests/ldr_test.c` can include it and run it against a simulated flash on your PC.

### Running with interrupts off

The loader keeps interrupts disabled the whole time. That removes a whole class of problems: no interrupt handler can run from flash while flash is being erased, and there is no shared state to protect. The price is that everything must be **polled**:

- `ldr_poll()` feeds the watchdog on every call and runs `usb_poll()` every 500 µs. The USB stack from Lesson 8 was designed to be polled from TIMER5 anyway, so here it is simply polled from the main loop instead.
- `ldr_progress()`, called after every sector, also calls `ldr_poll()`, so USB stays alive during a long run of sector writes.
- `ldr_ms()` builds a millisecond clock from the 24 MHz TIMER4 counter. A 32-bit counter at 24 MHz wraps every 2^32 / 24,000,000 ≈ 178.9 s, and a full install can take longer than that. The function keeps the remainder in `acc` and adds whole milliseconds to `ms`, so unsigned subtraction `now - last` stays correct across the wrap.

### `ldr_cstart()`: clear the RAM record first

The very first thing the loader does in C is `ldr_record_clear()`, which zeroes the RAM record. The comment explains why: "a crash below cannot loop through a warm reset". If the loader crashed with the RAM record still in place, the watchdog's warm reset would send the SPL straight back into the same crashing loader, forever. With the RAM record gone, only the *flash* record remains, and that one only matters after a real power cycle. So a crash leads to the old app (if intact) or one clean retry, never a tight loop.

Then it clears `.bss` and enters `ldr_main()`, which loops: poll USB, answer handshakes, honour the UBOOT key, and on `F0 22 24 35 7F F7` run `ldr_session()`. When the session succeeds, it waits 200 ms so the last reply leaves the USB buffer, detaches from the bus, and resets.

### `ldr_session()`: the actual install

**1. Header.** The same `ota_ufw()` as step 1. `flash.bin` must be at least `0x93000` bytes.

**2. Is this package encrypted for this chip?** This is the check that prevents the worst kind of brick. Remember that the app area is SFC-encrypted with the chip key, and the hardware decrypts it during XIP. Write an app encrypted with the wrong key and the CPU would execute garbage on the next boot, with no way to run any code to fix it.

So the loader reads the key *from the device itself*. `ldr_chip_key()` walks the JLFS entries in the device's own head (32-byte entries, each unscrambled and CRC-checked) until it finds `isd_config.ini`, reads its 32-byte blob, checks that CRC too, and decodes the key. Then it reads the first 32 bytes of the package's app area, decrypts them with that key, and checks the CRC of the entry they should form. If the CRC fails, the package was made for another key, and the loader returns `-6` before erasing a single sector.

**3. The app area, one 4 KiB sector at a time.** For each sector from `0x4000` to `0x93000`:

1. Read 4 KiB from the host (8 requests of 512 bytes).
2. Read the same sector from the device's flash and compare.
3. **If they are equal, skip it.** No erase, no write.
4. Otherwise erase it, program it in 256-byte pages (the flash chip's page size), read it back, and compare. If it does not match, try once more, and give up with `-11` if the second try also fails.

Skipping equal sectors does three things. It is faster, it saves flash wear, and it makes **resuming** cheap: after a power cut, the second run skips everything that was already written. I ran `ldr_test` with the same package as old and new: it made 1,148 requests and erased exactly one sector. The 1,148 requests are 1,144 for the app area (0x8F000 / 512), plus 2 for the header, 1 for the key check and 1 for the finish. The one erase is the sector holding the flash update record, in step 4.

**4. Finish.** Read `0xF0000000` up to four times. Notice that the result is *not* required: the loop just `break`s on the first answer and continues either way. By now the app area is written and verified, so there is nothing left to protect. The read only tells the host that the write is done. Then the loader clears the RAM record and scans the region `[0x93000, 0xFC000)` from the top, sector by sector, for flash records (256 bytes below each 4 KiB boundary, magic `0x5441`, valid CRC) and erases every one it finds.

### Walk through a power cut at every point

This is the exercise that justifies the whole design. Take each moment and ask what the next power-on does:

| Power lost... | Flash state | Next power-on |
| --- | --- | --- |
| during step 1, before the record is written | staging area partly written, no record | old app boots, `ota_boot_cleanup()` erases the leftovers |
| after the flash record, before the reset | loader staged, record in flash | SPL runs the loader; the host can run the install again |
| during step 2, mid-sector | app area half old, half new; record in flash | SPL runs the loader again; resume skips the finished sectors |
| after the app is written, before the record is erased | new app complete, record in flash | SPL runs the loader once more; every sector is equal, so it only erases the record |
| after the records are erased | new app, no record | new app boots, `ota_boot_cleanup()` finds nothing |

In no row is the device left without a way to boot something that can finish the job. And the SPL in the head is never rewritten, so even the worst case still has the chip's ROM update mode, which Section 5 shows how to use.

## 5. The PC side: two installers and a rescue tool

### `tools/fm1_install.py`: a file server with good manners

Read the file top to bottom; it is laid out in the order you would write it:

1. **Wire format.** `pack7`, `unpack7`, `response()` (build a `0x30` answer), `parse_request()`, `parse_identity()`. These mirror `ota.c` exactly.
2. **Package.** `product_of()` and `logical_image()` from Section 2.
3. **MIDI.** A tiny backend interface: `input_names()`, `output_names()`, `open()` returning a *link* with `send()`, `read(timeout)`, `drain()`, `lost` and `close()`. `MidoBackend` implements it with the `mido` library. The tests implement it with a simulated FM-1. Nothing above this layer knows which one it has.
4. **Updater.** The protocol logic.
5. **CLI.** Argument parsing, confirmation prompt, progress line, exit codes.

That backend seam is the main design lesson here. Because the updater only talks to an interface, `tests/install_test.py` can run the complete install, including unplugging, stalls and wrong identities, in a fraction of a second with no hardware. `DELAY` is a dict of every timeout so the tests can shrink them all at once.

The core of the updater is `serve()`:

```python
while True:
    pkt = link.read(DELAY["poll"])
    if pkt is None:
        if link.lost: return served, False, True          # port vanished
        if time.monotonic() - last > idle: return ...     # device went quiet
        continue
    fl, addr, n = parse_request(pkt) or skip
    if addr in (FINISH_CHECK, FINISH_WRITE):
        link.send(response(addr, b"success\0"))
        if addr == finish: return served, True, False
        continue
    if n > MAXDATA or addr + n > len(image):
        raise InstallError("badreq", ...)                 # never read past the package
    link.send(response(addr, image[addr:addr + n], fl))
```

It answers whatever the device asks for, until the device asks for the finish address of the current step. The host has no idea about sectors, keys or flash layout, and does not need any.

`install()` strings the steps together:

- **Model check.** The device's identity (`FM-1_600`) and the package's identity must name the same model (`model_of()` strips any `ota-` prefix and the version).
- **Already in update mode?** If the device answers as `ota-...`, an earlier install was interrupted and the loader is waiting. Skip step 1 and go straight to the write. This is the host half of the resume story from Section 4.
- **`check()`**: send the upgrade command, serve until `0xE0000000`, then wait up to 30 s for a port whose identity starts with `ota-`. The USB device really disappears and comes back with another product ID and name, so the installer must search for it again.
- **`write()`**: send the upgrade command to the loader and serve until `0xF0000000`. The idle limit is 180 s here, because the loader may spend a long time erasing.
- **`verify()`**: wait for a non-loader identity to come back, and check it equals the package's identity. If not, exit code 6, "mismatch".

Some safety details worth noticing:

- `PORT_RE` limits which MIDI ports are probed at all. Sending random SysEx to someone's synthesizer is rude and occasionally harmful.
- `load_package()` refuses packages without the `FELUCCA-LOADER-1` marker, unless the file is exactly the vendor's stock V15 (checked by SHA-256) or `--force` is given.
- Every error is an `InstallError` with a short code, mapped to a documented exit code. The messages tell the user what state the device is in, for example "nothing was written" or "run the install again to finish".
- One special case: M-VAVE's own "Open" firmware will only accept a package it was told about first. `arm()` sends command 49 to read its state and command 50 with the image length and SHA-256, and it only allows the stock V15 package through it.

### `web/fm1ota.js`: the same thing in the browser

The header says it plainly: "The same update as tools/fm1\_install.py, line for line". The constants, function names and error codes match. The differences are only where JavaScript forces them:

- Everything that waits is `async`, and `sleep()` is a `Promise` around `setTimeout`.
- The backend wraps **Web MIDI** (`webMidiBackend(access)`, where `access` is what the page got from `navigator.requestMIDIAccess({sysex: true})` in `app.js`). `WebMidiLink.read(ms)` is a nice small pattern: incoming messages either resolve a waiting `read()` immediately (the `waiters` list) or are queued (`q`). A timeout removes the waiter and resolves with `null`. This turns an event stream into "give me the next message, or nothing after N ms", which is the same call the Python code makes on a `queue.Queue`.
- `close()` only removes the listener and leaves the ports open, because the web page may be using the same port to play music.
- JavaScript bit operations work on 32-bit signed integers, so reading a 32-bit address like `0xF0000000` with `<<` would go negative. `le()` builds values with multiplication instead (`v * 256 + byte`), which stays exact up to 2^53.

Keeping two implementations in lockstep is expensive. The project makes it manageable by giving both the same structure and the same test scenarios (Section 6).

### The rescue path: `fm1_rescue.py` and `fm1_rescue.sh`

This is for a device whose firmware crashes so early that even safe mode cannot run. After 4 failed boots, the boot guard jumps to the chip's mask-ROM update mode, which appears on USB as `WL80UBOOT1.00` (`4C4A:8057`). That ROM speaks JieLi's own USB protocol, not MIDI. `fm1_rescue.py` uses `pyusb` (with `sudo`, because macOS claims the device as a disk) and:

1. loads JieLi's flash loader blob into RAM (downloaded from a pinned commit of a public tool, and checked against a SHA-256);
2. refuses to continue unless the chip key is `980F` and the flash ID is `856014`;
3. reads the *whole* flash and saves it as a backup before writing anything;
4. writes only 4 KiB sectors in `[0x4000, 0x93000)` that differ from stock V15, each erased, written and read back;
5. reads the whole flash again and compares it with the expected image.

That is the same policy as `ldr_core.c`, applied through a different door: never the head, only differing sectors, verify everything, check the key first. When you find the same rules in three independent pieces of code, they are probably the rules that matter.

`fm1_rescue.sh` is a one-command macOS bootstrap: it installs Apple's command line tools if missing, makes a Python venv, finds or downloads the stock firmware, checks its hash, and runs the Python tool with `sudo`. Note that it downloads from `charlesvestal/fm1-x0x` and the Python docstring talks about "X0X 0.2-beta". Both were inherited from the sibling X0X project and were not renamed for FM1-GM.

## 6. How it is tested without risking a device

Nobody wants to discover an installer bug by bricking hardware, so every piece of the chain has a host test, and all four use the same trick: **the code under test talks through hooks, and the test supplies fake hooks**. The firmware's `ota.c` and `ldr_core.c` call `ota_wire_send()`, `ota_erase()` and friends, never hardware. The installers call a backend. Swap in a simulation, and the real code runs on your PC.

| Test | Code under test | The fake | What it proves |
| --- | --- | --- | --- |
| `tests/ota_test.c` | `firmware/src/ota.c` (step 1) | a 1 MiB array as NOR flash, plus a fake host that answers read requests from a real `.fwsc` | the handshake is answered; a session commits; the staged loader equals the package's; the record is correct in flash and RAM; nothing is written outside `0xE0000..0xE4FFF`; boot cleanup erases it; a host that disappears or never says "success" leaves no commit and a clean area |
| `tests/ldr_test.c` | `firmware/loader/ldr_core.c` (step 2) | the same fake flash, pre-loaded with an *older* package, plus a valid record | the install completes; the app area equals the new package; the head is untouched; the record is cleared; a second run erases nothing; a package for another key is refused before any erase |
| `tests/install_test.py` | `tools/fm1_install.py` | `FakeFM1`, a simulated device that changes identity, unplugs, reboots, or stops answering on command | every exit code and message: unplugged in step 1, unplugged during the write, a loader that stops, the wrong model, a mismatch after reboot, the Open firmware arming, resume from update mode |
| `tests/web_install_test.mjs` | `web/fm1ota.js` | the same simulated FM-1, in JavaScript | the same scenarios, plus that the page's shipped `web/fm1gm.fwsc` has the loader marker and installs |

Two details are worth copying.

**The C tests include the real source file.** `ota_test.c` defines the hooks as `static` functions and then `#include`s `ota.c`, exactly as `main.c` does. No mocking framework, no linker tricks. This works because `ota.c` declares its hooks as `static` prototypes at the top and never touches hardware directly. If you write firmware logic this way from the start, testing it on the host costs almost nothing.

**Failures are injected through simple knobs.** `ota_test.c` has `mute_after` (stop answering after N requests) and `corrupt_at` (flip one served byte). The "host never confirms" case is clever: it runs a full session once to count the requests, then runs again with `mute_after = total - 1`, so everything is answered except the final confirmation. That tests the exact last-moment failure without hard-coding a number that would break when the package changes.

### Running them yourself

`tests/run_tests.sh` runs the step 1 and step 2 tests only when `build/fm1gm.fwsc` exists, and the step 2 test also needs the JieLi SDK, because it builds an "old" package with `fm1pkg_make.py`. Without the toolchain you can still run them against the package the web page ships:

```sh
cc -o /tmp/ota_test tests/ota_test.c && /tmp/ota_test web/fm1gm.fwsc
cc -o /tmp/ldr_test tests/ldr_test.c && /tmp/ldr_test web/fm1gm.fwsc web/fm1gm.fwsc
python3 tests/install_test.py
node tests/web_install_test.mjs
```

I ran all four in this session and they all passed. With the same package as "old" and "new", `ldr_test` reports 1,148 requests and 1 sector erase, which is the resume case from Section 4. It is a weaker test than the real one (the app area never differs), so treat it as a demonstration, not as a substitute for the full run.

## 7. Exercises

Do these on paper or in a scratch copy. None of them needs hardware.

1. **Pack by hand.** Run `pack7` by hand on the 7 bytes `00 59 11 00 00 00 FF` and check you get `00 32 45 00 00 00 40 7F`. Then explain why the length grows by 8/7, and why the last output byte can carry fewer than 7 real bits.
2. **Three CRCs, one answer.** Compute the CRC16 of the ASCII bytes `"123456789"` with `ota_crc16()` in C, `crc16()` in `build.py`, and the table version in `fm1pkg_make.py`. All three must give `0x31C3` (the published check value for CRC-16/XMODEM). Then explain how the table version turns 8 loop iterations per byte into one lookup.
3. **Read the identity.** Write a 10-line Python script that prints the identity of `web/fm1gm.fwsc` from its marker bytes, and the length of its logical image. You should get `FM-1_600` and 609,641.
4. **Decode the directory.** Extend the script to unscramble the UFW header and entry list with `enc()` and print each entry's type, name, offset and length. Compare with the table in Section 2.
5. **Find the marker.** In the logical image, find `FELUCCA-LOADER-1` inside `ota.bin`. Work out from the formats in Section 2 why it sits exactly where it does, and why `ota.c` can find it without decompressing anything.
6. **Break the overflow check.** Replace `FL_IN` with the naive `off >= lo && off + n <= hi` and find values of `off` and `n` (as `uint32_t`) that pass the naive check but write outside `[lo, hi)`. Then explain why that would hit the SPL on a 1 MiB chip.
7. **Power-cut table.** Add rows to the table in Section 4 for: power lost while `ota_stage_head()` is writing the 32-byte head, and power lost while the loader erases the record sector. Is the device still recoverable in both cases? Which line of code makes it so?
8. **Inject a fault.** In a scratch copy of `ldr_test.c`, make the fake `ldr_prog()` silently drop every write to one particular sector. Predict the return code before you run it, then run it. (Hint: look at the retry loop in step 3.)
9. **Design question.** Why does the step-1 confirmation (`0xE0000000`) block the commit, while the step-2 confirmation (`0xF0000000`) is only a courtesy? Write two or three sentences.
10. **Build your own.** Design, on paper, a minimal update scheme for a device that has 256 KiB of flash, runs from flash, and has a 16 KiB ROM bootloader you cannot change. Decide where the updater lives, what record tells the bootloader to run it, what is written last, and what happens on a power cut at each step. Compare your answer with this lesson's design.

When you can do 5, 7 and 10 without looking, you understand this part of the code well enough to write it.

---

← [[Lesson 8: The USB stack|Lesson-8-The-USB-stack]] · [[Contents|Home]] · [[Lesson 10: The web pages|Lesson-10-The-web-pages]] →
