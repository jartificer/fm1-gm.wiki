How settings and 64 songs are kept in flash so that pulling the power at any moment never loses or corrupts a saved song. Files: `firmware/src/storage.c` (all 405 lines), `firmware/src/app/plat_store.c`, the `st_*` glue in `firmware/src/main.c`, and `tests/storage_test.c`.

By the end you should be able to write a small crash-safe, log-structured store for any NOR flash, and know how to test it.

## 1. What NOR flash allows

Everything here follows from three physical rules of the flash chip. The host fake in Stage 4 enforces exactly these:

1. **Erase** works on a whole 4 KiB sector at a time and sets every bit to **1** (every byte to `0xFF`). It is slow (tens of milliseconds) and the chip wears out after roughly 100,000 erases per sector.
2. **Program** can only change bits from 1 to 0. You can't write a `1` over a `0` without erasing the whole sector again.
3. A single program operation can't cross a 256-byte **page** boundary.

And one rule of the world: **the power can go at any instant**, including halfway through an erase or a program. After a power cut, a sector being erased may be partly erased, and a page being programmed may be partly programmed. You can't know which bytes made it.

The design question is: how do you replace old data with new data so that, whatever the moment of the cut, you end up with either the complete old version or the complete new one?

## 2. The core trick: write the commit record last

Both stores in this file use the same idea, which is worth memorising:

1. Write the new data **somewhere other than** where the old data is.
2. Write a small **header** for the new data **last**. The header includes a checksum of the data and a checksum of itself.
3. On load, a version counts only if its header is valid **and** its data matches the header's checksum. Among valid versions, the one with the highest sequence number wins.

Walk through the failure cases:

| Power cut during… | What's in the new location | Result on next boot |
| --- | --- | --- |
| erasing the new location | garbage or `0xFF` | no valid header: old version wins |
| programming the data | partial data, header still `0xFF` | no valid header: old version wins |
| programming the header | partial header | header checksum fails: old version wins |
| after the header | complete header and data | new version wins (higher sequence) |

There is no moment at which neither is valid, and the old one is never touched until the new one is complete. The header is the **commit record**: the single write that switches from old to new. Databases do the same with a commit record in their journal.

Why does an erased header fail? Because `0xFFFFFFFF` isn't the magic number. Why does a half-programmed header fail? Because some bits are still 1 that should be 0, so its CRC doesn't match. That's why every header ends with `hcrc`, a CRC of the header itself.

## 3. Small objects: A/B copies

The settings and the panel calibration are small objects (under 4 KB). Each has two sectors, copy A and copy B (`st_sector(obj, copy)`).

### 3.1 The header

```c
typedef struct {
    uint32_t magic;          // "X0X0": this is one of ours
    uint16_t type, slot;     // which object; which copy
    uint32_t seq, len, crc;  // sequence number; payload length; payload CRC
    uint32_t rsv[2];         // written as 0xFFFFFFFF (the erased value)
    uint32_t hcrc;           // CRC of everything above
} st_hdr_t;                  // 32 bytes, at offset 0 of the sector
```

The payload starts at offset 256, on its own page, so programming the payload and programming the header never share a page.

### 3.2 Saving: `st_save()`

```c
cur  = st_current(obj, &h);                     // which copy is current (or -1)
seq  = cur < 0 ? 0u : h.seq;
base = st_sector(obj, cur == 0 ? 1u : 0u);      // write the OTHER copy
copy src into st_buf;                           // the flash driver needs a RAM source
st_erase(base);
for each 256-byte page: st_prog(base + 256 + off, ...);   // payload
h = {magic, obj, copy, seq + 1, len, crc(payload), 0xFF.., hcrc};
st_prog(base, &h, sizeof h);                    // the commit record, last
read it back and check it; if not, return -7
```

The **read-back** at the end catches a chip that's write-protected or failing: without it, the UI would say "SAVED" when nothing was saved. Never report success you haven't verified.

### 3.3 Loading: `st_current()`

Read both headers (cheap: 32 bytes each). If B is valid and newer than A (or A is invalid), try B's payload; if its CRC is bad, fall back to A; if A is bad too, try B again; else nothing. Only the winner's payload is read, which keeps boot fast.

The sequence number alternates writes between A and B, so each sector gets half the erases. And since one copy is always untouched during a save, the worst case is losing the change you were making, never the setting itself.

## 4. The song store: a tiny log-structured file system

Songs are harder. There are 64 slots, a song can be anywhere from about 150 bytes to about 32 KB (several sectors), and the flash for songs is only 71 sectors (\~284 KB). Giving each slot two fixed regions big enough for the largest song would need 64 × 2 × 32 KB = 4 MB. So the store shares all 71 sectors among all slots, like a file system.

Read the comment above `SS_MAGIC`; it's the design in 10 lines. In my words:

- A save writes the song as a **new version** into free sectors, one sector per 4,064-byte **part**, each part with its own 32-byte header.
- Every save gets the next **global sequence number** (`gseq`), shared by all its parts.
- At boot, the store **scans** every sector's header and works out, for each slot, the newest version whose parts are all present and correct.
- Every sector that isn't part of a slot's current version is free: old versions, torn saves, empty sectors.

This is a **log-structured** design: you never update in place, you only append new versions and let old ones become garbage. Real flash file systems (JFFS2, LittleFS, SPIFFS) and SSD firmware work on the same principle.

### 4.1 The part header

```c
typedef struct {
    uint32_t magic, gseq;                      // "FMSS"; which save
    uint8_t slot, part, nparts, bars;          // which slot; part i of n; song info for the list
    uint16_t len, tempo;                       // this part's bytes
    uint16_t nev, rsv;
    uint32_t total;                            // the whole song's bytes
    uint32_t crc;                              // of this part's bytes
    uint32_t hcrc;                             // of this header
} ss_hdr_t;                                    // 32 bytes
```

Each header carries a few facts about the song (bars, tempo, notes, size) so the Songs view can list all 64 slots without parsing any songs. The store itself never interprets the song bytes: `song_stream` and `song_parse` (Stage 2) do that, through the `fill` callback and `ss_getc()`. **Storage moves bytes; the app owns the format.**

### 4.2 The index in RAM

```c
static uint8_t  ss_slot[SS_NSEC], ss_part[SS_NSEC];  // per sector: which slot and part (or SS_FREE)
static uint32_t ss_gseq[SS_NSEC];                    // per sector: which save
static uint32_t ss_cur[SS_NSLOTS];                   // per slot: the gseq of its current version (0: empty)
static ss_info_t ss_info[SS_NSLOTS];                 // per slot: facts for the list
static uint32_t ss_top, ss_next;                     // highest gseq seen; free-sector cursor
```

Nothing about "where each song lives" is stored in flash as a table. The truth is the set of headers; the RAM index is rebuilt from them at every boot. That's the big simplification of a log-structured store: there's no table to keep consistent, so there's no table to corrupt.

A sector is **live** if it belongs to the current version of its slot:

```c
static int ss_live(uint32_t i) { return ss_slot[i] != SS_FREE && ss_gseq[i] == ss_cur[ss_slot[i]]; }
```

Everything not live is free to reuse.

### 4.3 Boot: `ss_scan()`

Two passes:

1. **Every sector:** read the header. If it's valid, raise `ss_top` to its `gseq`, **even if the body turns out bad**. Then check the body's CRC; only if it's good record the sector's slot, part and gseq.
2. **Every part 0:** for each slot, find the candidate version with the highest gseq; count how many sectors carry that slot and gseq with a part number below `nparts`; if the count equals `nparts`, all parts are present, and this becomes the slot's current version.

Why raise `ss_top` for rotten sectors too? Because the next save's number must never equal a number still lying around in flash. A sector can have a valid header but a payload that fails its CRC on this boot, for example a read glitch or a weak cell. It's left out of the index, but it still carries its gseq, say 40. If 40 were handed out again, the new save's parts and that old sector would share a number. On a later boot where the old sector happens to read correctly, the scan could count it as one of the new save's parts and assemble a song from pieces of two different saves. Never reusing a number makes "same gseq" mean "same save". **Identifiers that mark a transaction must be unique forever, including across failures.**

### 4.4 Saving: `ss_save()`

```c
np = number of parts = ceil(total / 4064);
if (np > ss_free_sectors()) return -10;          // no room
g = ++ss_top;                                    // a brand-new save number
for each part p:
    pick the next free sector from the rotating cursor (not live, not already taken by this save)
    erase it
    fill(st_buf, p * 4064, len)                  // ask the app for this part's bytes
    program the payload page by page
    program the header, last
    read back header and payload; if wrong, return -7
    record it in the index
ss_cur[slot] = g;                                // only now is the new version the song
```

The old version's sectors are still live during the whole save, because `ss_cur[slot]` still points at the old gseq. They become free only in the very last line. So:

- A power cut anywhere in the loop leaves an incomplete new version, which the next scan ignores. The old song wins.
- The flip happens in RAM at the end, and on the next boot the scan reproduces it from the headers.

One consequence is that resaving a song needs enough free sectors for both copies at once, which the `plat.h` comment mentions: "a song that is resaved needs its sectors free again".

**Page-safe programming.** The payload starts at offset 32, so it isn't page-aligned. The loop computes how many bytes fit before the next 256-byte boundary:

```c
uint32_t a = base + SS_HDR + off, n = 256u - (a & 255u);   // bytes left in this page
if (n > len - off) n = len - off;
```

`a & 255` is the position within the page (a cheap `a % 256`). The first program fills the rest of the first page (224 bytes); later ones are whole pages.

**Wear spreading.** `ss_next` is a cursor that moves forward through the sectors and wraps around. Each save starts looking for free sectors where the last one left off, so erases are spread across the area instead of hammering the first free sector every time. That's a simple form of **wear levelling**.

### 4.5 Deleting: order matters

```c
for (pass = 0; pass < 2u; pass++)    // the older versions, then the song
    for each sector of this slot:
        if (pass == 1 || it's not the current version) erase it
```

Why erase the older versions first? Suppose you erased the current version first and the power went before the old versions were erased. On the next boot, the scan would find an **old** version, complete and valid, and bring it back. The user deleted a song and got an older version of it back. Erasing from oldest to newest means a cut at any point leaves either nothing or the version the user last saw. **When deleting versioned data, delete the oldest first.**

### 4.6 Reading: a byte stream across sectors

`ss_open(slot)` finds part 0 of the current version and loads it into `st_buf`. `ss_getc()` returns one byte at a time; at the end of a part it finds and loads the next one, checking its header and CRC again. It returns `-1` at the end and `-2` if anything is unreadable, which is exactly the `get()` contract `song_parse()` expects (Stage 2). So the parser reads straight from flash, one 4 KB sector buffer at a time, without ever holding the whole song's bytes.

## 5. The CRC

```c
static uint32_t st_crc_add(uint32_t c, const void *p, uint32_t n)   // zlib CRC-32, 4 bits per step
{
    static const uint32_t T[16] = { ... };
    c = ~c;
    while (n--) {
        c ^= *b++;
        c = (c >> 4) ^ T[c & 15u];
        c = (c >> 4) ^ T[c & 15u];
    }
    return ~c;
}
```

This is the standard CRC-32 used by zip, PNG and Ethernet, so you can check it against any library. The usual fast version uses a 256-entry table (1 KB) and processes a byte per step. This one uses a 16-entry table (64 bytes) and two steps per byte. Half the speed, a sixteenth of the table: the right trade where flash is precious and CRCs are computed rarely.

A CRC detects accidental corruption (torn writes, bit rot) very reliably. It isn't a security measure: anyone can forge one.

## 6. The glue and the guard rails

`storage.c` only declares three hooks, `st_read`, `st_erase`, `st_prog`. `main.c` implements them for the device (Stage 1):

- Reads happen in 256-byte chunks with interrupts off, so audio is never blocked for long.
- Before erasing, `audio_silence()` zeroes the audio buffer, because interrupts are off during the erase and the DMA would otherwise loop stale sound.
- `FL_STORE_OK(off, n)` refuses any erase or program outside the data area and the settings sectors. A bug that computed a wrong address can't overwrite the firmware itself. **Put a guard at the lowest layer that can do irreversible damage.**

`plat_store.c` then wraps the store for the app, refusing everything if the flash chip didn't identify correctly at boot (`flash_ok`).

The flash map, from the comment at the top: settings at `0xFC000`, panel calibration at `0xDC000`, songs in `0x97000–0xDBFFF` and `0xDE000–0xDFFFF`. The update loader's staging area and the stock firmware's user patches are deliberately left alone.

## 7. How it's tested

From Stage 4: `tests/storage_test.c` runs this exact code against the strict NOR fake and injects power cuts with `fail_after`: the save stops after 1, 2, … 39 program operations, and each time the test checks the slot holds the old song or the complete new one, nothing else. It also tests the A/B objects with a cut after the payload and after the header. If you change anything in `storage.c`, that test is your safety net.

## 8. What to take away

- Learn the rules of your medium: erase granularity, 1→0 programming, page limits, wear.
- Never overwrite the only good copy. Write elsewhere, then commit with one small header written last.
- Checksum the data and the header itself; let invalid mean "never happened".
- Highest valid sequence number wins. Never reuse a sequence number, even one from a failed write.
- Rebuild the index from the headers at boot instead of keeping a table that could go stale.
- Read back what you wrote before saying it's saved.
- Delete old versions before the current one.
- Spread erases with a rotating cursor.
- Keep storage format-agnostic: bytes in, bytes out, through callbacks.
- Guard addresses at the lowest layer. Test with injected power cuts at every step.

## 9. Exercises

1. A song is 10,000 bytes. How many parts? How many bytes in the last one? How many `st_prog` calls does the payload need for the first part (remember it starts at offset 32)?
2. Walk through `st_save` for the very first save of the settings (both copies erased). Which copy is written, and with what `seq`?
3. `ss_next` starts at 0 at every boot. What does that mean for wear if the device is power-cycled after every save? Suggest a way to restore the cursor at boot without storing anything new.
4. Explain, with a concrete sequence of events, the resurrected-song bug that deleting oldest-first prevents.
5. Why does `ss_scan` require `ss_part[i] == 0` to consider a version, and count the parts with `ss_part[j] < np`?
6. Design (on paper) an A/B store for a single 100-byte record on a flash with 64 KB erase blocks, where erasing a block takes 1 s. How would you avoid erasing on every save? (Hint: append records within a block, and erase only when it's full.)
7. Write a 100-line version of the A/B object store in C against a RAM fake like the one in `storage_test.c`, with a `fail_after` injector, and test it.

Next and last stage: the sound engine, `firmware/src/dsp/gm.c`.

---

← [[Stage 5: The UI|Stage-5-The-UI]] · [[Contents|Home]] · [[Stage 7: The sound engine|Stage-7-The-sound-engine]] →
