How MIDI messages become audio: a 16-channel General MIDI sample player with 24 + 8 voices, compressed samples, high-quality interpolation, envelopes, a filter and a reverb, all inside a 5.8 ms deadline on a small single-precision CPU. Files: `firmware/src/dsp/gm.c` (all of it), `gm.h`, `gm_wave.h`, `fastmath.h`, and for background `tools/gen_wavetable.py`.

This is the hardest stage. Read `gm.c`'s header comment (not `gm.h`'s, which still describes an older FM synth). By the end you should be able to write a polyphonic sample player and understand the main trade-offs of real-time DSP.

## 1. The big picture

```
            offline (tools/, on your PC)                        on the device (gm.c, audio interrupt)
FluidR3 SoundFont ──sf2_reduce.py──▶ fm1gm.sf2 ──gen_wavetable.py──▶ gm_wavetable.h (const, in flash)
                                                                         │
MIDI from seq.c ──▶ gm_midi() ──▶ channels (16) ──▶ voices (24 melodic + 8 drum)
                                                     │ per voice, per 32-frame chunk:
                                                     │   decode ADPCM → interpolate → filter → envelope → pan
                                                     ▼
                                       mix L, mix R, reverb send ──▶ reverb ──▶ safety check ──▶ out
```

The expensive sound design happens offline in Python (Stage 7's optional reading): choosing one sample per instrument, finding seamless loops, matching levels to FluidSynth. The device only has to play those samples back well. That split, **heavy analysis offline, light playback online**, is the most important design decision in the engine.

The engine's public API (`gm.h`) is tiny: `gm_init`, `gm_reset`, `gm_panic`, `gm_midi(status, d1, d2)`, `gm_render(l, r, n)`, plus `gm_load`/`gm_shed` for overload. Everything runs in the audio interrupt, called from `seq_render` (Stage 3).

## 2. The data: zones and samples

`gm_wave.h` defines two record types, filled in by the generated `gm_wavetable.h`:

- **`gmw_smp_t`, a sample:** where its compressed data starts, how many points, its loop `[ls, le)` (or a one-shot), its original sample rate, and the ADPCM decoder state at the loop start (more on that below).
- **`gmw_zone_t`, a zone:** a key range of one program (or one drum), pointing at a sample, with the SoundFont's playback parameters: root key, tuning, key tracking, volume envelope, filter cutoff and resonance, a modulation envelope for the filter, drum pan and exclusive class (for hi-hat choke), tremolo, gain.

Parameters are kept **in SoundFont units**: timecents for times (seconds = 2^(tc/1200)), cents for pitch and cutoff, centibels for levels. They're converted when a note starts (`tsec()`, `cents_hz()`, `fm_db2lin()`). Keeping the source's units in the tables means the generator stays a straight copy and the conversions live in one place.

`zone_for(prog, note)` finds the zone: `GMW_PROG[prog]` .. `GMW_PROG[prog + 1]` is the range of zones for that program (the same "offsets into a flat array" layout as the song's tracks in Stage 2), then a linear search for the key range, falling back to the nearest zone.

All tables are `const`, so they live in flash and are read in place (XIP, Stage 1). 420 KB of samples could never fit in 96 KB of RAM.

## 3. Channels and MIDI

Each of the 16 MIDI channels has a `chan_t`: program, volume (CC7), expression (CC11), pan (CC10), modulation (CC1), sustain (CC64), reverb send (CC91), pitch bend and its range. `gm_midi()` is a `switch` on the status's high nibble:

- `0x90` note on: on channel 10 (index 9), `drum_hit()`; otherwise `note_on()`. **Velocity 0 means note off**, a MIDI rule everyone forgets once.
- `0x80` note off: ignored on the drum channel, because drums ring out by themselves.
- `0xB0` controllers: stored in the channel. CC64 off releases sustained notes. CC120 cuts all sound instantly; CC123 releases all notes; CC121 resets controllers.
- **RPN for bend range:** MIDI sets "registered parameters" in two steps: CC101/CC100 select the parameter, then CC6 sets its value. The channel remembers the selection (`rpn_msb`, `rpn_lsb`) and CC6 only changes the bend range if RPN 0,0 is selected. Reset sets the selection to 127,127 ("none").
- `0xC0` program change, `0xE0` pitch bend (14 bits: `d1 | d2 << 7`, centred at 8192).

The gain laws follow the GM recommendation: `chan_gain()` is `(vol/127)² × (expr/127)²` (40·log10 each), and `pan_gains()` is **equal-power panning**: left = sin((1 − p) · 90°), right = sin(p · 90°), so left² + right² = 1 and a sound doesn't get quieter in the middle.

## 4. Voices and allocation

A **voice** is one playing sample: `voice_t` holds the sample position, decoder state, interpolation history, pitch, envelope and filter state. There are two pools, `vo[24]` for melodic notes and `dr[8]` for drums, so a busy drum part can't steal piano notes and vice versa (GM Level 1 asks for 16 + 8; the VOICES setting allows 8–24 melodic).

`voice_alloc(c, note, layer)` picks a voice in this order:

1. **The same key on the same channel again:** reuse ("restrike") its voice. A piano doesn't get two copies of the same string.
2. A **free** voice.
3. The **quietest released** voice (key up and not sustained): it's fading anyway.
4. Otherwise the **oldest**. Each start increments `age_ctr`; the age is `age_ctr - v->age`, an unsigned subtraction that stays correct when the counter wraps (same trick as `fm1_ms` in Stage 1).

That's **voice stealing**, a policy every synth needs. Compare it to `act_add` in Stage 3: the same idea, with musically better choices.

Restriking has a subtlety in `voice_start()`: if the voice was already playing, its interpolation history is filled with the last output value instead of zeros, so the waveform continues from where it was and there's no click.

**Drums** (`drum_hit`): a drum note reuses its own voice if it's already sounding, and a drum with an **exclusive class** (the hi-hats) releases any other drum in the same class over 30 ms: a closed hi-hat chokes an open one, as on a real kit. If no voice is free, the quietest is stolen.

**Honky-tonk Piano** (program 3) is a nice trick: two voices per key (`layer` 0 and 1), the grand piano's sample detuned ±9 cents, each at 0.71 (≈3 dB down) so the pair is as loud as one. The beating between them is the honky-tonk sound, with no extra sample data.

## 5. Pitch: the phase accumulator

A sample recorded at middle C plays back at C if you step through it one point per output frame, adjusted for the sample's own rate. To play other notes you step faster or slower:

```c
v->semi  = ((note - z->root) * z->kt + z->tune + cents) * 0.01f;   // semitones from the recorded pitch
v->ratio = s->rate * INV_SR;                                       // 14,700 / 44,100 = 1/3
...
semi = v->semi + bend * bend_range / 8192 + vibrato;
inc  = v->ratio * fm_exp2f(semi * (1.0f / 12.0f));                // points per output frame
```

Each semitone multiplies the speed by 2^(1/12). `inc` is how many sample points to advance per output frame: 1/3 at the recorded pitch (the samples are at 14.7 kHz), 2/3 an octave up, and so on. The position is kept as an integer index `pos` plus a fraction `frac`, and each frame does `frac += inc` and decodes a new point every time `frac` passes 1. It's the same fractional accumulator as the sequencer's clock (Stage 3), at audio rate.

The mod wheel adds **vibrato**: a 5.5 Hz sine LFO, up to 50 cents deep, added to `semi` once per chunk.

`inc` is clamped to `INC_MAX` = 12. Remember that number; it comes back in section 10.

## 6. Decoding: IMA ADPCM

The samples are stored as **4-bit IMA ADPCM**, four times smaller than 16-bit PCM. Instead of storing each sample value, ADPCM stores a 4-bit code for the **difference** from a prediction, scaled by a step size that adapts to the signal:

```c
step = IMA_STEP[idx];                    // current step size, from an 89-entry table
dq = step >> 3;                          // reconstruct the difference from the 3 magnitude bits
if (nb & 4u) dq += step;
if (nb & 2u) dq += step >> 1;
if (nb & 1u) dq += step >> 2;
pred += nb & 8u ? -dq : dq;              // bit 3 is the sign
pred = clamp(pred, -32768, 32767);
idx += IMA_IDX[nb & 7u];                 // big codes grow the step, small ones shrink it
idx = clamp(idx, 0, 88);
```

Two points per byte, low nibble first (`pos & 1`). It's cheap (shifts and adds), standard (WAV files use it), and good enough at 14.7 kHz for one-sample-per-instrument playback.

**The catch: ADPCM is stateful.** Each point depends on `pred` and `idx` from all the points before it. When playback reaches the loop end and jumps back to the loop start, the decoder needs the state it had *at the loop start*, or the loop would come out distorted. So `gen_wavetable.py` runs the decoder offline, records `pred` and `idx` at the loop start, and stores them in the sample record (`lpred`, `lidx`). At `pos == le`, the engine jumps back and restores them:

```c
if (pos == le) { pos = ls; pred = v->lpred; idx = v->lidx; }
```

That's what "its loop replaying exactly" in the header comment means. **When you compress something stateful and need random access into it, store the decoder state at each entry point.** Video codecs do the same with keyframes.

## 7. Interpolation: why 8-point sinc

The output position falls between sample points. How you fill in the value between them decides how clean the sound is.

- **Nearest point** or **linear interpolation** are cheap, but they leave strong "images" of the signal at high frequencies, heard as a fizz or hiss over the sound. The README says linear or cubic leave them only 17–19 dB down.
- **Windowed sinc** is the theoretically correct interpolator (sinc is the ideal low-pass filter), cut to a finite length by a window. FM1-GM uses 8 points and a **Kaiser window** (β = 5), which pushes the images 50–60 dB down.

Computing sinc and Bessel functions per sample would be far too slow, so `sinc_init()` precomputes a **table**: the 8 tap weights at 33 positions between two points (`sinc_tab[NPH + 1][NTAP]`). Each row is normalised to sum to 1, so a constant signal passes at exactly its level. At render time:

```c
float ph = frac * NPH;                        // which of the 32 intervals
int k = (int)ph;
const float *a = sinc_tab[k], *b = sinc_tab[k + 1], *h = hist + hp;
ph -= (float)k;                               // fraction within the interval
for (i = 0; i < NTAP; i++)
    o += h[i] * (a[i] + (b[i] - a[i]) * ph);  // linear blend between the two nearest rows
```

A table of 33 rows with linear interpolation between rows is the standard way to get a high-quality fractional delay cheaply.

**The history ring, stored twice.** The last 8 decoded points live in `hist[16]`. Each new point is written at `hist[hp]` **and** `hist[hp + 8]`, then `hp` advances modulo 8. That way, `hist + hp` is always 8 contiguous values in order, oldest first, with no wrap-around check in the inner loop. It's a classic trick: double the buffer to get a contiguous window for free.

**Two cheaper modes:**

- When `inc >= 1.5` (a note played well above the sample's pitch), several points pass per output frame. Then the engine averages them (`box`, using `INV_N[cnt]` to avoid a division) instead of interpolating, a crude low-pass that reduces aliasing.
- Under CPU load (`lin_mode`), every voice falls back to linear interpolation, about a third of the work. `gm_load(pct)` turns it on when a render takes over 70 % of its budget, and off only after 517 renders in a row (3 s) under 45 %. Two thresholds and a hold time are **hysteresis**: without them the mode would flicker on and off every block. `gm_shed()` (drop the quietest voice) is the last resort if a block is late even in linear mode.

## 8. Envelopes and the filter: control rate vs audio rate

The engine renders in **chunks** of up to 32 frames (0.7 ms). The header comment says it plainly: *per chunk each voice works out its pitch, envelopes and filter coefficients once, then runs a tight per-sample loop*. Things that change slowly (envelopes, filter cutoff, vibrato) are computed at **control rate** (once per chunk); only the sample decode, interpolation, filter and gain run at **audio rate**. This is how virtually every software synth fits in its budget.

### 8.1 The volume envelope

A SoundFont envelope has five stages, and `voice_t.st` follows them: `ST_ATT` (attack), `ST_HOLD`, `ST_DEC` (decay to the sustain level), then sustain while the key is held, and `ST_REL` (release) after.

- **Attack** rises linearly to 1.
- **Decay and release** fall **exponentially**, which is what sounds natural. SoundFont defines their times as the time to fall 100 dB, so per chunk the level is multiplied by a constant: `fall_k(t, n) = 2^(−16.6 · n / (t · 44100))` (16.6 = log2 of 100 dB as an amplitude ratio).
- When a released voice falls below 3·10⁻⁴ (about −70 dB), it's freed.

The envelope gives a value `a0` at the start of the chunk and `a1` at the end. The per-sample loop **ramps linearly** between them (`amp += da`). Without the ramp, the gain would jump every 32 frames, producing "zipper noise". **Compute at control rate, interpolate to audio rate.**

Some zones scale hold and decay with the key (`khold`, `kdec`): lower notes ring longer, like a real piano.

### 8.2 The filter

Each zone can have a resonant low-pass filter, with a second envelope moving its cutoff. When the cutoff is effectively open (≥ 13,000 cents with any envelope), the filter is skipped entirely (`filt == 0`), a big saving.

The filter is a **TPT state-variable filter** (topology-preserving transform, the form from Vadim Zavalishin's *The Art of VA Filter Design*):

```c
g   = tan(π · fc / fs);                 // per chunk
a1c = 1 / (1 + g (g + k));  a2c = g · a1c;  a3c = g · a2c;
// per sample:
v3 = x − ic2;
v1 = a1c · ic1 + a2c · v3;
v2 = ic2 + a2c · ic1 + a3c · v3;
ic1 = 2 v1 − ic1;   ic2 = 2 v2 − ic2;
y = v2;                                  // the low-pass output
```

It's stable when the cutoff changes every chunk (older digital filter forms can blow up when modulated), accurate up to high frequencies thanks to the `tan` pre-warp, and cheap per sample. If you write one filter in your career, write this one.

`fm_flush()` on the filter state replaces tiny values with zero. As a filter decays, its state can become a **denormal** float, which on many CPUs is extremely slow. Flushing them is standard DSP hygiene.

## 9. Mixing and reverb

Each voice adds into three buses for the chunk: `mix_l`, `mix_r` and `mix_rev` (the reverb send, scaled by the channel's CC91). The voice loop does that with three multiply-adds per sample using precomputed gains (`gwl`, `gwr`, `gwv`).

The reverb is **Freeverb-style**: four **comb filters** (delay lines with feedback, lengths 1,116–1,356 samples, chosen not to share factors so their echoes don't line up) in parallel, then two **all-pass filters** per side in series to diffuse the echoes into a smooth tail. Inside each comb's feedback, `comb_z = y · 0.75 + comb_z · 0.25` is a one-pole low-pass, the **damping** that makes high frequencies die faster, as in a real room. Using different all-pass lengths for left and right gives stereo width from a mono input. The whole reverb is about 40 lines; reading it next to a Freeverb description is a good exercise.

The channel meters on screen use "fast up, slow down": a new level replaces the meter if higher, otherwise the meter decays by 0.5 % per chunk. Classic peak-meter ballistics.

## 10. The safety net, and the bug that motivated it

The README's safety notice says firmware up to 0.9.8 could make a sudden, very loud noise on the highest notes. The comments in `gm.c` tell the story:

- When several points pass per frame, the box average uses `INV_N[cnt]`, a table of 1/n. At the very top of the range (high note + full bend + vibrato), `cnt` could exceed the table's size, and the code read past its end. That garbage value was about 3·10³²: finite, so it didn't immediately look wrong, but it became infinity and NaN downstream and got stuck in the reverb's feedback, at full scale after the clipper.

The fixes are layered, and each layer is a lesson:

1. **Clamp the cause:** `inc` is limited to `INC_MAX` = 12, and `INV_N` has 14 entries (up to 13 points: 12, plus one on a note's first frame). The two numbers are documented together. The use is also guarded: `cnt < sizeof INV_N / sizeof INV_N[0]`.
2. **Ignore what can't be played:** notes above C9 are dropped in `note_on`.
3. **Catch anything else:** at the end of every chunk, `gm_render` sums the magnitudes of the output and the reverb state:

```c
if (!(sum < GUARD_MAX * 2.0f * (float)n)) {   // false for a NaN too
    gm_panic();
    gm_resets++;
    return;                                   // drop this chunk
}
```

Note the `!(sum < limit)` instead of `sum >= limit`. Every comparison with NaN is false, so `sum >= limit` would let a NaN through, while `!(sum < limit)` catches it. One NaN anywhere poisons the sum, so a single check covers every voice and the reverb. The limit is 60 dB above anything a real mix reaches. On failure, everything goes silent: a click instead of a wall of noise.

4. **Test it:** `test_top_notes` and `test_nan_guard` (Stage 4), with `gm_test_poison()` to inject a NaN or 3·10³² on purpose, and the engine tests run under AddressSanitizer, which would have flagged the original read past `INV_N` immediately.

**In code that drives speakers, assume something will go wrong, and make the failure quiet.**

## 11. Performance habits worth copying

- **Chunked processing** with control-rate parameters (section 8).
- **State in locals.** In `voice_render`, the per-sample loop copies `frac`, `pos`, `pred`, `idx`, `hist`, the filter state and so on into local variables, runs, and writes them back after. The compiler can then keep them in registers instead of reloading them from the struct (it can't prove the struct isn't aliased by the output buffers).
- **Tables over maths:** sinc taps, ADPCM steps, `INV_N` instead of division.
- **Skip work:** no filter when it's open; free voices aren't rendered; freed as soon as inaudible.
- **Single precision only, no libm.** `fastmath.h` provides `fm_exp2f`, `fm_tanf`, `fm_tanhf`, `fm_sin_turns` and so on as polynomial approximations. Its header lists each function's accuracy, and `tests/host/fastmath_test.c` checks every bound against the real libm. The gm test build uses `-Wdouble-promotion` so an accidental `double` (a literal without `f`) fails the build: on this CPU it would be a slow software routine.
- **Compiled at -O2** as its own unit (Stage 1), while the rest is -Os.

## 12. What to take away

- Do the heavy analysis offline; keep the real-time part a lean player.
- Voices plus a stealing policy; separate pools for things that mustn't steal from each other.
- Pitch is a phase increment: `inc = rate_ratio × 2^(semitones/12)`, with a fractional accumulator.
- Stateful compression needs saved decoder state at every jump target.
- Interpolation quality is audible; precompute a windowed-sinc table and blend between rows.
- Double the ring buffer to read a contiguous window.
- Control rate for slow things, audio rate for samples, and linear ramps in between.
- Use the TPT SVF; flush denormals.
- Hysteresis for any mode switch driven by a noisy measurement.
- Check `!(x < limit)` to catch NaN; fail silent.

## 13. Exercises

1. A note 7 semitones above a sample's root, with the sample at 14,700 Hz and the output at 44,100 Hz. What is `inc`? How many points does the decoder consume per 32-frame chunk?
2. Decode by hand: `pred = 1000`, `idx = 20` (step 50), nibble `0b1101`. What are the new `pred` and `idx`?
3. Why must `hist` be stored twice instead of once with `% NTAP` in the inner loop? Estimate how many extra operations per output sample the modulo version would cost.
4. `fall_k` uses 16.609640. Derive it from "fall by 100 dB".
5. What would you hear if `voice_render` applied `a1` to the whole chunk instead of ramping from `a0`? Try it in the host build and listen to `build/host/gm_test`'s WAV output.
6. In `voice_alloc`, why is the restrike check done over all `GM_NVOICE` voices but the free and steal searches only over `nv`?
7. Write a minimal sample player in C: one 16-bit PCM sample with a loop, linear interpolation, an attack/release envelope at control rate with per-sample ramps, 8 voices with oldest-voice stealing, rendering a short melody to a WAV file. Then replace linear interpolation with a 4-point windowed sinc table and compare.

This is the last stage. Together with Stages 1–6, you've now seen every part of FM1-GM except the USB stack, the update installer and the web pages, which the overview lists as optional tracks.

---

← [[Stage 6: Power-safe storage|Stage-6-Power-safe-storage]] · [[Contents|Home]] · [[Lesson 8: The USB stack|Lesson-8-The-USB-stack]] →
