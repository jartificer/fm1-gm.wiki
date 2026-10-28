How firmware for a device you may not have on your desk gets tested on an ordinary computer. Files: `host/gm_host.c`, `host/build_host.sh`, `host/gm_web.c` (skim), `tests/run_tests.sh`, `tests/scenarios/*.gm`, `tests/host/gm_test.c`, `tests/storage_test.c`.

By the end you should be able to set up the same kind of harness for your own embedded project, and you'll have a sandbox for experimenting with every later stage.

## 1. Run it first

On any Linux or macOS machine with a C compiler, Python 3 and Pillow:

```
tests/run_tests.sh
```

I ran it on a fresh checkout of commit `fcc7655`. Every test passed:

```
  ok   fastmath
  ok   encoder
  ok   uac
  ok   trs
  ok   gm
  ok   gm-asan
  ok   storage
  skip update-path tests (no build/fm1gm.fwsc: run ./build.sh)
  ok   installer
  ok   web-installer
  ok   web-songs
  ok   host-build
  ok   scenario-bar
  ok   scenario-drums
  ok   scenario-length
  ok   scenario-move
  ok   scenario-record
  ok   scenario-themes
  ok   scenario-tracks
  ok   host-build-asan
  ok   scenario-bar-asan  ... (all seven again under the sanitizers)
all tests passed
```

The update-path tests are skipped because they need the device toolchain to build a real package. Everything else runs on a plain PC. Afterwards, look in `build/scenarios/record/`: there are PNG screenshots of the device's screen (`boot.png`, `recording.png`), WAV files of what it played (`keys.wav`, `playback.wav`), and `midi_out.txt`. Open them. That is the device's real UI and sound engine, running on your computer.

## 2. The idea: swap the bottom layer

Recall from Stage 1 that the app only talks to hardware through `plat.h`. The test strategy follows directly from that:

```
            device build                         host build
  +----------------------------+     +----------------------------+
  | ui.c  settings.c  link.c   |     | ui.c  settings.c  (same)   |
  | seq.c  gm.c                |     | seq.c  gm.c       (same)   |
  | storage.c                  |     | storage.c         (same)   |
  +----------------------------+     +----------------------------+
  | plat_fm1.c  usb.c  lcd.c   |     | gm_host.c: fake buttons,   |
  | HAL: registers, ISRs, DMA  |     | framebuffer, RAM flash,    |
  |                            |     | WAV writer, script reader  |
  +----------------------------+     +----------------------------+
```

Everything above the line is compiled from the same files. Only the bottom changes. This is sometimes called **hexagonal architecture** or **ports and adapters**; in embedded work it's usually just called a HAL plus a simulator. The payoff is that every one of the 1,700 lines of UI logic can be tested without hardware.

`host/build_host.sh` shows the build. Note `-DOM_HOST`, which the sources check in a few places (for example `GM_POOL` becomes empty, since a PC has no `.pool` section), and `-ffp-contract=off`, which forbids fused multiply-add so the host computes **bit-identical** floats to the device. Without it, a test's expected audio could differ slightly between machines.

## 3. Inside `gm_host.c`

`gm_host.c` is a single file that, like `main.c` on the device, `#include`s the app sources and supplies everything below `plat.h`. Read it top to bottom. It has five parts.

### 3.1 The screen

`lcd_fill` and `lcd_blit` write into `static uint16_t fb[240 * 240]`, a 240×240 RGB565 framebuffer, instead of sending pixels over SPI. Then it includes the real `gfx.c`, so all the text and shape drawing is the device's own. `png_write()` saves the framebuffer as a PNG, written by hand with uncompressed deflate blocks so there's no dependency on zlib. That function is a nice small lesson in the PNG format by itself.

### 3.2 The controls

```c
static uint32_t now_ms, held_btn, held_keys, master = 2048;
static int32_t enc_acc[NE];
uint32_t plat_buttons(void) { return held_btn; }
uint32_t plat_keys(void)    { return held_keys; }
int32_t plat_enc(int role)  { int32_t v = enc_acc[role]; enc_acc[role] = 0; return v; }
```

Plain variables that the script sets. `plat_enc` returns the steps since the last call and resets, exactly the contract `plat.h` promises.

### 3.3 MIDI

MIDI in is a ring the script pushes into; MIDI out is written to `midi_out.txt` with a timestamp and counted, so tests can check "a clock went out" or "the last note sent was 62 on channel 10".

### 3.4 Flash: a realistic fake

This part is worth studying closely:

```c
static uint8_t nor[0x100000];                   // 1 MiB, like the real chip
static int st_erase(uint32_t off) { memset(nor + off, 0xFF, 4096); ... }   // erase sets all bits
static int st_prog(uint32_t off, const void *src, uint32_t n)
{
    if ((off & 0xFFu) + n > 256u) { fprintf(stderr, "flash: a program crosses a page"); exit(1); }
    for (i = 0; i < n; i++)
        nor[off + i] &= p[i];                   // programming can only clear bits
    ...
}
```

It doesn't just store bytes. It models how NOR flash really behaves: erase sets every bit to 1 in a 4 KiB sector, programming can only change 1s to 0s (hence `&=`), and one program operation can't cross a 256-byte page. A fake that's too forgiving hides bugs; this one fails loudly when the storage code breaks a rule the real chip would silently punish. **Make your fakes as strict as the real thing.**

Then it includes the real `storage.c` and `plat_store.c` on top. So the song store under test is the device's code, against a device-like flash.

### 3.5 Time: the simulated device loop

```c
static void run_ms(uint32_t ms)
{
    for (i = 0; i < ms; i++) {
        now_ms++;
        while (audio_due_ms <= (double)now_ms) {          // an audio block is due
            seq_render(blk, 256, master);                 // the "audio interrupt"
            ...                                           // peak meter, WAV
            audio_due_ms += 256.0 * 1000.0 / 44100.0;     // next one in 5.8 ms
        }
        if (now_ms >= ui_due) { ui_due = now_ms + 16; ui_frame(); }   // the main loop's frame
        else ui_input_only();
    }
}
```

Time is **simulated**, not real. `now_ms` advances one millisecond per iteration, and an audio block is rendered whenever 5.8 simulated ms have passed. Because nothing depends on the wall clock, a 15-second scenario runs in a fraction of a second and produces exactly the same result every time. Tests that depend on real time are slow and flaky; tests on simulated time are fast and deterministic.

It also measures how long each render really took on your CPU and prints it at the end (`render 0.2% of real time (host CPU)`). That's a rough sanity check, not a device measurement.

**What this does not simulate.** On the device, the audio interrupt can fire in the middle of `ui_frame()`. On the host, `seq_render` only ever runs *between* UI calls. So the host tests can't find a race condition between the main loop and the audio interrupt. That's exactly why the code is so careful about its context rules (Stage 1): the simulator can't check them for you. Know what your test harness can't see.

### 3.6 The script interpreter

`main()` reads a script one line at a time and dispatches on the first word: `wait`, `press`, `release`, `tap`, `hold`, `key`, `tapkey`, `turn`, `spin`, `master`, `battery`, `midi`, `wav`, `wavstop`, `peakreset`, `shot`, `leds`, `expect`, `reboot`, `echo`. The full list is in the comment at the top of the file.

A few are worth noticing:

- `tap PLAY` holds the button for 40 simulated ms then releases it, like a finger. `hold SEL 1200` holds it 1.2 s, for long-press behaviours.
- `turn K3 2` turns an encoder two detents, 80 ms apart, which exercises the UI's acceleration logic. `spin` sends all detents at once with acceleration off, for exact values.
- `reboot` clears the settings, **fills the song in RAM with `0xA5` garbage**, and boots again from the simulated flash. If the song comes back correct, it really was saved and reloaded. Filling with a recognisable pattern instead of zeros catches code that accidentally relies on zeroed memory.
- `expect WHAT VALUE` checks a named piece of state. The `expect()` function is a long `if`/`else` chain mapping names like `playing`, `trknev1`, `evnote0`, `dirty`, `free`, `sellit` to the actual variables. `VALUE` can be a number or a bound like `<5` or `>0`. Each check prints `ok` or `FAIL`, and any failure makes the program exit with status 1.

This is a tiny **domain-specific language** for driving the device. It took maybe 200 lines and it makes writing a new test as easy as writing down what a user does.

## 4. Reading a scenario

Open `tests/scenarios/record.gm`:

```
# Record a track in real time, play it back, save it, reboot, find it again.
wait 600
shot boot.png
expect view 0
expect tempo 120
# a few keys on track 1 (Acoustic Grand), stopped: they sound, nothing is recorded
wav keys.wav
tapkey 7
tapkey 11
tapkey 14
wait 1500
wavstop
expect nev 0
expect peak_db_min -40
# arm REC, then PLAY: a bar of count-in (2 s at 120), then record
tap REC
tap PLAY
wait 2000
key 7 down
wait 200
key 7 up
...
expect trknev1 3
```

Read it as a story: boot, play three keys while stopped (they should sound, `peak_db_min -40` checks the output was louder than −40 dBFS, but `nev 0` checks nothing was recorded), arm record, play, wait out the count-in, play three notes, check three notes were recorded. Further down it saves, reboots, and checks the song is still there.

Each scenario tests a feature end to end through the real UI: `bar.gm` (bar editing), `drums.gm` (the drum track's key mapping), `length.gm` and `move.gm` (step length and move), `themes.gm` (colour schemes, screenshot per theme), `tracks.gm` (track settings, mute, solo). The comment at the top of each says what it covers. When the author added MOVE mode (the most recent commits), `move.gm` came with it.

**Exercise for your sandbox:** copy `record.gm` to a scratch file, change it, and run it directly:

```
sh host/build_host.sh
mkdir -p /tmp/out && build/host/gm_host my_test.gm /tmp/out
```

## 5. Unit tests for the engine and sequencer: `gm_test.c`

The scenarios test through the UI. `tests/host/gm_test.c` tests the engine and sequencer directly, by posting commands and analysing the audio. Its pattern:

```c
#define CHECK(c, ...)  /* print a message and count a failure if c is false */
static void run(uint32_t frames)     // render, 256 frames at a time, as the device does
static void meter_reset(void)        // reset peak / RMS measurement
static double rms(void)
```

The tests make **musical assertions** about the signal:

- `test_programs`: every one of the 128 programs makes sound when a note is played (RMS above a floor), doesn't clip (peak < 1.0), and goes quiet after note-off (tail < 0.002), leaving no voices allocated.
- `test_drums`: every drum sounds, is centred (left and right within 1 dB), and stops; an open hi-hat is choked by a closed one.
- `test_sustain`: held notes keep a steady level, meaning the sample loops are working.
- `test_controllers`: CC7 at 50 really is quieter; the sustain pedal holds notes and releasing it releases them.
- `test_top_notes`: notes above C9 are ignored. This test exists because of the loud-noise bug mentioned in the README's safety notice, which was fixed in 0.9.9. **When you fix a dangerous bug, add a test that fails without the fix.**
- `test_nan_guard`: deliberately poisons a voice or the reverb with NaN (`gm_test_poison`, compiled only under `OM_HOST`) and checks the engine's safety net resets once and then works again.
- `test_polyphony_cost`: all voices at once don't clip, and the overload fallback to linear interpolation kicks in and recovers.
- `test_record_play`: records two notes by posting MIDI commands at precise frame offsets, checks they land on the expected ticks with the expected lengths, then plays them back and checks the timing in the MIDI log to within one audio block (256 + 32 frames).

Notice the tolerances: `abs(len - 24) <= 2`, `<= 256 + 32 frames`. Audio and timing tests need tolerances that match how the system works (here, block and chunk sizes). A test that demands exact equality where the design allows jitter would be brittle.

`gm_test` also runs under **AddressSanitizer** (`gm-asan`), and the whole app runs again under ASan and UBSan (the `-asan` scenarios). The comment in `run_tests.sh` explains why: *"a read past a table is silent on the host, noise on the device"*. On the device there's no memory protection for small overruns, so the PC with sanitizers is the best place to catch them.

## 6. Testing power-loss safety: `storage_test.c`

`tests/storage_test.c` uses the same strict NOR fake, plus one addition:

```c
static int fail_after = -1;     // torn-write injection: stop after N programs
static int st_prog(...) {
    if (fail_after == 0) return -9;     // "power cut": every later write fails
    if (fail_after > 0) fail_after--;
    ...
}
```

The test saves a song with the power "cut" after 1, 2, 3, … 39 program operations, and after each one checks that the slot still holds **either the old song or the new one, never garbage, and never the new one too early**. That's **fault injection**: systematically simulate the failure at every possible point. It's the only convincing way to test a crash-safety claim. We'll look at why the store survives this in Stage 6.

## 7. The web build: the same trick again

`host/gm_web.c` is a third implementation of `plat.h`, for WebAssembly. It's built freestanding (`-ffreestanding -nostdlib`, no Emscripten), so it supplies its own `memset`, `memcpy`, `memmove` and `memcmp` at the top. Functions the JavaScript calls are marked with:

```c
#define WEB(name) __attribute__((export_name(#name)))
```

`web/emu.js` sets buttons and keys, calls `web_run(ms)` (the same simulated-time loop), reads the framebuffer to draw it on a canvas, and pulls audio into a Web Audio worklet. The flash array is saved in the browser between visits. Same code, a third platform, for the cost of one more adapter file. The JavaScript tests in `tests/web_song_test.mjs` then load that `.wasm` in Node and test the web editor's song format against the firmware's own parser.

## 8. What to take away

- Put hardware behind an interface, and write a simulator for it. It pays back many times.
- Make fakes as strict as the hardware: flash that only clears bits, pages that can't wrap.
- Simulate time. Tests become fast and deterministic.
- Know what the simulator can't show you (here: interrupt races).
- A small scripting language for user actions makes end-to-end tests cheap to write and easy to read.
- Assert on behaviour you can measure: levels, timing within a stated tolerance, state after reboot.
- Run tests under sanitizers on the host, because the device won't tell you.
- Test crash safety by injecting the failure at every point.
- Every serious bug fix gets a regression test.

## 9. Exercises

1. Run `tests/run_tests.sh` yourself and open `build/scenarios/record/recording.png` and `playback.wav`.
2. Write a scenario that sets the tempo to 90 with the PRESETS encoder, records one note, saves, reboots, and checks the tempo and note count survived. (Hint: look at how `record.gm` saves and at the `tempo` expectation.)
3. In `gm_host.c`, the `reboot` command fills the song with `0xA5`. Give an example of a bug that would pass with zeros but fail with `0xA5`.
4. Explain why a race between `ui.c` and `seq_render()` can't show up in these tests. Then propose a way a host harness could find one (think about running the render at random points, or in a real thread).
5. Add an `expect` for something not yet exposed, for example the current octave of the keys. (It's already there as `oct`; find another, such as a track's pan, and add it.)
6. `test_record_play` allows 256 + 32 frames of timing error. Using what you learned in Stage 3, derive where each of those two numbers comes from.

Next stage: the UI, `firmware/src/app/ui.c`.

---

← [[Stage 3: Playback and recording|Stage-3-Playback-and-recording]] · [[Contents|Home]] · [[Stage 5: The UI|Stage-5-The-UI]] →
