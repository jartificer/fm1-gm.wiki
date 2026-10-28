Boot, memory, interrupts and the main loop. Files: `firmware/crt0.S`, `firmware/app.ld`, `firmware/src/main.c`, `firmware/src/app/main_fm1.c`, `firmware/src/app/plat.h`, `firmware/src/app/plat_fm1.c`, plus a peek at `firmware/hal/fm1_isr.S`, `fm1_audio.h`, `fm1_irq.h` and `fm1_input.h`.

By the end you should be able to sketch, from memory, how a bare-metal audio device boots and what runs when.

## 1. The big picture in one paragraph

There is no operating system. The chip jumps into our code, our code sets up memory by hand, starts two hardware interrupts (one that fills the audio buffer, one that scans the keys), and then sits in an infinite loop that draws the screen. Everything the device does happens in one of those three places. The rest of the codebase is just functions called from them.

## 2. How the code is compiled: the unity build

Open `firmware/src/main.c`. It contains almost no code. It is a list of `#include`s, and some of them include **`.c` files**:

```c
#include "fm1_time.h"      // HAL: header-only, every function static inline
...
#include "libc.c"
#include "lcd.c"
#include "gfx.c"
...
#include "app/plat.h"
#include "usb.c"
#include "storage.c"
#include "ota.c"
#include "app/panel.c"
#include "app/plat_fm1.c"
#include "app/settings.c"
#include "app/ui.c"
#include "app/link.c"
#include "app/main_fm1.c"
```

This is a **unity build**: the compiler sees one giant file. Why do it?

- The HAL (`firmware/hal/*.h`) is header-only: every function is `static`. A static function is visible only in its own compilation unit, so everything that calls the HAL has to be in the same unit.
- The compiler can inline across what would otherwise be file boundaries, which shrinks the code (this unit is built `-Os`, for size).
- **Order matters.** A function must be declared before it is used. That's why `main.c` has forward declarations sprinkled between includes, like `static void audio_silence(void);` before `storage.c`, and why `main_fm1.c` comes last: it calls everything.

Two files are deliberately *not* in this unit: `dsp/gm.c` (the engine) and `dsp/seq.c` (the sequencer). `tools/build.py` compiles them separately at `-O2` (for speed) because they run inside the audio interrupt. They don't touch hardware, so they don't need the HAL. They talk to the rest only through their headers, `gm.h` and `seq.h`.

You'll also see small glue functions in `main.c` that adapt one module's needs to another's. For example `storage.c` expects three hooks, `st_read`, `st_erase`, `st_prog`; `main.c` implements them on top of the flash driver, adding safety checks (`FL_STORE_OK`) and muting audio before an erase. Same pattern for `ota_*` and `link_*`. This is **dependency inversion without function pointers**: the module declares what it needs, and the file that includes it provides it.

## 3. Memory: the linker script

Open `firmware/app.ld`. A linker script tells the linker where in the address space each kind of data goes.

| Region | Address | What goes there |
| --- | --- | --- |
| `XIP` | `0x02000120`, \~580 KB | Code and constants, executed directly from flash ("execute in place"). Includes the 420 KB sample bank. |
| `RAMTEXT` | `0x01C00000`, 24 KB | Code that must run from RAM: the flash driver. You can't execute from flash while erasing it. |
| `RAM` | `0x01C08000`, 96 KB | `.data` (initialised globals) and `.bss` (zeroed globals). |
| `POOL` | `0x01C20000`, 336 KB | `.pool`: big zeroed buffers, e.g. the song's 8,192 notes and the undo copy. |
| `NOINIT` | `0x01C7C000` | `.noinit`: **not** cleared at boot. Survives a reset. |
| stacks | `0x01C74000..0x01C7C000` | user and supervisor stacks, each with a 256-byte guard band below it. |

The C code picks a region with an attribute:

```c
#define OM_POOL __attribute__((section(".pool")))   // plat.h
struct om_dbg {...} om_dbg __attribute__((section(".noinit")));
struct bootguard_s bootguard __attribute__((section(".noinit")));
```

`.noinit` is the trick that lets the firmware remember things across a crash: the boot counter, the crash report, and debug counters. RAM keeps its contents through a reset; only power loss clears it. Each `.noinit` struct starts with a **magic number** so the code can tell "left by a previous run" from "random power-on garbage".

The linker script also exports symbols like `_bss_start`, `_bss_end`, `_data_load`. They aren't variables; their *addresses* are the boundaries. That's why `main_fm1.c` declares them as `extern uint32_t _bss_start[];` and uses them as pointers.

## 4. Boot, step by step

### 4.1 `crt0.S`: the first instructions

The chip's bootloader (the SPL) maps the app at `0x02000120` and jumps to its first byte. `crt0.S` saves the CPU state the SPL left (for debugging), disables interrupts (`cli`), points the two stack pointers at `_ustack_top` and `_sstack_top`, and calls `fm1_cstart`. C can't run without a stack, which is why this part is assembly.

### 4.2 `fm1_cstart()`: making C work

In `main_fm1.c`, read `fm1_cstart` from the bottom of the file. In order:

1. `fm1_time_init()`, `fm1_reset_reason()`: start the tick counter, record *why* we reset (power-on, watchdog, software).
2. `fm1_wdt_arm(0x0D)`: arm the **watchdog** (about 8 s). If the main loop stops calling `fm1_wdt_feed()`, the chip resets. This is the defence against hangs.
3. **The boot guard.** `bootguard` lives in `.noinit`:

   ```c
   if (bootguard.pending) bootguard.failed++;   // last boot never reached "healthy"
   bootguard.pending = 1;                        // this boot is on probation
   if (bootguard.failed >= 4u) fm1_enter_uboot();   // give up: chip's update mode
   p3 |= (bootguard.failed >= 2u) << 8;          // 2 failures: safe mode
   ```

   Later, the main loop clears `pending` after 30 s of running. So a firmware that crashes during startup over and over falls back first to safe mode (USB on so you can reinstall, no audio) and then to the chip's own update mode. This is what stops a bad update from bricking the device.
4. `fm1_irq_init()`: point all 128 interrupt vectors at "fatal" stubs, so any unexpected interrupt produces a crash report instead of random behaviour.
5. **C runtime setup, by hand:**

   ```c
   for (d = _bss_start; d < _bss_end; d++) *d = 0;          // zero .bss
   for (d = _pool_start; d < _pool_end; d++) *d = 0;        // zero .pool
   for (s = _data_load, d = _data_start; d < _data_end; s++, d++) *d = *s;   // copy .data from flash
   for (s = _rt_load, d = _rt_start; d < _rt_end; s++, d++) *d = *s;         // copy RAM code
   ```

   On a PC the OS loader does this for you. Here you do it yourself. Note the `safe_mode` flag is smuggled through `p3`, a local variable, because `safe_mode` is in `.bss` and would be wiped by the loop above.
6. `fm1_guard_enable(...)`: turn on hardware memory protection (stack overflow, writes to code, bad bus access).
7. `fm1_main()`.

### 4.3 `fm1_main()`: bringing the device up

The order is deliberate:

1. Check the flash chip's ID. If it's not the expected part, `flash_ok = 0` and nothing ever writes to flash.
2. LCD on, splash screen.
3. If `safe_mode`, go to `safe_main()` and never return.
4. If the previous run crashed (`fm1_crash` in `.noinit`, magic `"CRSH"`), show the crash PC for 2.5 s.
5. Input, ADC, panel calibration table, LED map.
6. `seq_init()` (creates the default song and starts the sound engine), `settings_load()`, `song_boot_load()`. **All before audio starts**, so the first audio interrupt sees a complete song.
7. `audio_init()`: start the DMA. From here the audio interrupt fires every 5.8 ms.
8. `usb_start()`, the TRS MIDI UART, then `fm1_timer5_start(isr_timer5, 4)`: the 10 kHz input timer.
9. `fm1_irq_enable_all()`: interrupts on.
10. `ui_init()`, then the main loop.

A general rule to take away: **initialise data before starting the thing that consumes it**, and start interrupts last.

## 5. Interrupts: the two real-time contexts

### 5.1 How an ISR is wired

The CPU needs an ISR to save registers and end with a special return (`rti`). clang can't emit the required `csync` before `rti`, so `fm1_isr.S` defines a small assembly wrapper per interrupt that saves registers, calls the C function, restores and returns:

```asm
FM1_ISR isr_timer5, fm1_timer5_irq
FM1_ISR isr_alnk0,  fm1_alnk0_irq
```

`fm1_irq_attach(n, handler, prio)` writes the wrapper's address into the vector table and sets the priority (0–7). The C body is an ordinary function.

### 5.2 The audio interrupt (priority 3)

The audio hardware (ALNK0, an I2S interface to the codec) plays from a buffer in RAM by DMA. The buffer `abuf` is split into two **halves** of 256 stereo frames each. While the DMA plays one half, the CPU fills the other. When the DMA crosses into a new half it raises an interrupt: "the half I just left is free, refill it". This is **double buffering**, the standard way to do audio on any platform.

```c
void fm1_alnk0_irq(void)
{
    uint8_t p = fm1_audio_pending();
    fm1_audio_ack_aux(p);
    if (p & FM1_AUDIO_HALF) {
        uint32_t half = fm1_audio_free_half();
        render_block(&abuf[half * HALF_WORDS]);
        fm1_audio_ack_half();
        if (fm1_audio_free_half() != half) {   // DMA already moved on: we were too slow
            om_dbg.late++;
            audio_xruns++;
        }
    }
}
```

256 frames at 44.1 kHz is 5.8 ms. That is the **deadline**. If `render_block` takes longer, the DMA plays a half that wasn't refilled and you hear a glitch (an "xrun").

`render_block` calls `seq_render()` (Stage 3) and measures itself with `fm1_ticks()`. It keeps a smoothed CPU load (`cpu_q8`, a fixed-point number with 8 fractional bits, averaged as `(old*15 + new)/16`) for the screen, and feeds the load to `gm_load()` so the engine can switch to cheaper interpolation. If even that's too slow, `gm_shed()` drops a voice. **Measure your deadline and degrade gracefully** is the lesson.

### 5.3 The timer interrupt (10 kHz, priority 4)

`fm1_timer5_irq` runs every 0.1 ms and does three jobs:

1. `fm1_input_tick()` (in `fm1_input.h`): the keys, buttons and encoders are wired as an 11-column matrix behind a shift register. Each tick selects the next column, reads the rows, and lights that column's LEDs. A full scan is 11 ticks (\~1.1 ms). Debouncing and the encoder decoder run once per full scan. Results land in the `fm1_in` struct.
2. Every 5th tick (2 kHz): USB. `usb_poll()` moves USB MIDI packets into and out of ring buffers; `uart_midi_poll()` reads the TRS jack.
3. Keeps `fm1_ms`, the millisecond clock, by accumulating hardware ticks.

**Why is the timer priority higher than audio?** Because a render can take several milliseconds, and the matrix scan must keep its rhythm. The comment explains that when the timer was lower priority, a render blocked the scan, so encoder steps were lost and LEDs flickered. So the timer **nests** inside the audio interrupt.

But nesting creates a hazard. `usb_poll()` touches the MIDI rings that the audio render also uses. So when the timer fires while a render is running (`om_dbg.in_audio == 1`), it only sets `usb_due = 1` and the poll waits for the first tick outside the render:

```c
if (sub % 5u == 0u) usb_due = 1;
if (usb_due && !om_dbg.in_audio) { usb_due = 0; usb_poll(); uart_midi_poll(); }
```

The USB audio stream (`uac_service`) is the exception: it can't wait, and it only touches its own endpoint and its own ring, so it runs nested. Reading these two comments carefully teaches you how to reason about what may interrupt what.

## 6. The main loop

The main loop is the third context. It can be interrupted by both ISRs at any time. Each iteration:

```c
for (;;) {
    fm1_wdt_feed();                       // "I'm alive"
    usb_retry(fm1_ms);
    if (fm1_ms > 30000u && bootguard.pending) { bootguard.pending = 0; bootguard.failed = 0; }
    // MASTER knob and battery from the ADC, smoothed
    // OCT- + OCT+ held 5 s: update mode
    link_service();                       // SysEx from the web editor
    ota_service();                        // firmware update handshake
    ...
    if (fm1_ms - last_frame >= 16u) { last_frame = fm1_ms; ui_frame(); }   // ~60 fps
    else ui_input_only();
}
```

Points worth noticing:

- **The watchdog is fed in exactly one place.** If anything below it hangs, the device resets. Long operations (flash erase, OTA) feed it themselves.
- **Smoothing with an exponential moving average in integers.** `knob += (a * 16 - knob) / 8;` keeps the knob value scaled by 16 for precision, and moves 1/8 of the way to each new reading. Then `master_q12 = (k10 * k10) >> 8` squares it, so the volume knob feels logarithmic-ish rather than linear. The battery uses `/32`, much slower, because the voltage sags while audio plays.
- **Wrap-safe time comparisons.** `fm1_ms - last_frame >= 16u` works even when `fm1_ms` overflows (after 49 days), because unsigned subtraction wraps too. Always compare durations, never absolute times.
- **Frame pacing.** The UI draws at most every 16 ms. In between it only polls input (`ui_input_only`), so button presses aren't delayed by drawing.

## 7. How the contexts talk

This is the most important concept in the stage. The rules:

| Data | Written by | Read by | How it's made safe |
| --- | --- | --- | --- |
| `fm1_in` (keys, buttons, encoder steps) | timer ISR | main loop | `volatile`; small reads; encoder steps "taken" atomically (`fm1_enc_take`) |
| USB MIDI in ring `midi_in_q` | timer ISR (`usb_poll`) | main loop (`plat_midi_in`) | single-producer single-consumer ring |
| Command ring `cmdq` | main loop (`seq_post`) | audio ISR (`seq_render`) | single-producer single-consumer ring |
| The song, the engine | audio ISR | main loop reads for drawing | only the audio ISR writes, except while `seq_lock` is set |
| `seq_tick`, `gm_ch_level`, CPU load | audio ISR | main loop | `volatile` scalars, read-only for the reader |
| `master_q12` | main loop | audio ISR | one aligned 32-bit word, atomic on this CPU |

The **single-producer single-consumer (SPSC) ring** appears three times. Learn it once:

```c
#define MQ 64u
static uint32_t q[MQ];
static volatile uint32_t w, r;     // free-running counters, never wrapped by hand

// producer (one context only)
if (w - r < MQ) {                  // not full (works across overflow)
    q[w % MQ] = item;
    RING_PUBLISH();                // compiler barrier: write the slot before the index
    w++;
}

// consumer (one other context only)
if (r != w) { item = q[r % MQ]; r++; }
```

It's safe without locks because each index has exactly one writer, and the barrier stops the compiler from moving `w++` before the slot write. `MQ` must be a power of two so `% MQ` stays correct when the counters wrap at 2³².

When the main loop needs to do something bigger than a ring can carry, like replacing the whole song, it sets `seq_lock`. While that's set, `seq_render` skips commands and playback (but still renders the engine, so sustained notes keep sounding). That's a coarse lock built from one flag, safe because only the main loop writes it and the ISR only checks it.

Flash erase is the last case. Erasing blocks the CPU from reading flash, and code runs from flash, so interrupts must be off for the duration. With interrupts off, the audio DMA keeps looping the old buffer, which would be an ugly buzz, so `st_erase()` calls `audio_silence()` first to zero the buffer. And `st_read()` reads in 256-byte chunks with interrupts off for each, so audio never waits long.

## 8. The platform interface: `plat.h`

`plat.h` is the contract between the app and the hardware. The app (`ui.c`, `settings.c`) never touches `fm1_in` or registers; it calls `plat_buttons()`, `plat_keys()`, `plat_enc(role)`, `plat_midi_in()`, `plat_leds()`, `plat_song_save()`.

`plat_fm1.c` implements it for the device. It's thin, but it does real translation:

- **Logical vs physical buttons.** The matrix numbers buttons 0–13 by wiring position. `panel.c` holds a calibration table, `panel.btn[B_PLAY]`, mapping printed labels to matrix ids (you can re-teach it by holding OCT− and OCT+ at power-on). `plat_buttons()` remaps the bits so the app sees `B_PLAY`, `B_REC` and so on.
- **Encoder direction.** `plat_enc()` multiplies by `panel.dir[role]` so clockwise is always positive.
- **LEDs without flicker.** `plat_leds()` builds the whole new LED picture in a local array, then copies it into `fm1_led[]` column by column. Clearing then relighting in place would let the 10 kHz scan catch a dark moment.

`host/gm_host.c` implements the same functions with a script and a framebuffer (Stage 4). Because the app only knows `plat.h`, it can't tell the difference.

## 9. Crashes and safe mode

If the CPU faults (bad address, stack overflow caught by the guard), the vector points at a stub that saves all registers and calls `fm1_fault_c()` in `fm1_irq.h`. That fills `fm1_crash` in `.noinit` (vector, PC, return address, branch trace) and calls the app's `fm1_fault()`, which stops audio, paints a red screen with the numbers, waits 4 s and reboots. On the next boot `fm1_main` sees the crash record and shows the PC. Combined with the boot guard you get a layered recovery:

1. Hang: the watchdog resets.
2. Crash: red screen, reboot, PC shown.
3. Two failed boots: safe mode (no audio, USB on, installer works).
4. Four: the chip's built-in update mode.

There is one more gem in `fm1_irq_init()`: a long comment explaining why the divide-by-zero trap is disabled. clang computes `1/x` *before* the `if` that guards it (legal, because float division doesn't trap in C's model), so the trap fired on code that was actually correct. A real bug found on hardware, written down where the next person will look.

## 10. What to take away

- A bare-metal program sets up its own C runtime: stacks, `.bss`, `.data`.
- A linker script decides where things live; section attributes let C pick.
- Audio is double buffering plus a hard deadline. Measure it.
- Know your contexts. For every shared variable, know who writes it and who reads it.
- An SPSC ring with free-running indices and a barrier is the lock-free way to talk between contexts.
- Keep hardware behind a small interface, and the app becomes testable on a PC.
- Build recovery into boot: watchdog, crash record, boot counter, safe mode.

## 11. Exercises

1. Without looking, list the three contexts, what each one does, and their priorities.
2. Why is `safe_mode` passed through `p3` instead of being set directly before the `.bss` loop?
3. `HALF_FRAMES` is 256. What would change if it were 128? Think about the deadline, the CPU overhead per interrupt, and latency from key press to sound.
4. `seq_post()` is called from the main loop. What would break if `midi_in()` were moved into the timer ISR, calling `seq_post()` from there as well?
5. Write, on paper, an SPSC ring of 32 `uint16_t` values with `push` and `pop`. Then explain why `w - r < N` is still correct after `w` wraps past `0xFFFFFFFF`.
6. Find the one place `fm1_wdt_feed()` is called in the main loop. Name two other places in `main_fm1.c` that feed it, and say why each needs to.

Next stage: the song's data model and its byte format, in `dsp/seq.h` and the first part of `dsp/seq.c`.

---

← [[How the code works|Home]] · [[Contents|Home]] · [[Stage 2: The song's data model|Stage-2-The-songs-data-model]] →
