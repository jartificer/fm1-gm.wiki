How the sequencer keeps time, plays notes, records what you play, and edits bars and steps. File: `firmware/src/dsp/seq.c`, from the `playback` section to the end. Read the comment at the top of `seq.c` first; it summarises this whole stage in ten lines.

By the end you should be able to write a sample-accurate, tick-based MIDI sequencer with real-time and step recording.

## 1. Where the sequencer runs

Everything here runs inside `seq_render()`, which the audio interrupt calls every 5.8 ms to produce 256 frames (Stage 1). That gives the sequencer two properties for free:

- **It's in sync with the audio.** Time is counted in samples actually rendered, not in milliseconds from a timer, so playback never drifts against the sound.
- **Nothing else changes the song while it runs.** The main loop only posts commands, and `seq_render` executes them at the start of each block.

```c
void seq_render(int32_t *out, uint32_t n, uint32_t gain_q12)
{
    if (!seq_lock)
        while (cq_r != cq_w) { exec(&cmdq[cq_r % NCMD]); cq_r++; }   // 1. apply commands
    while (n) {
        uint32_t k = n > GM_CHUNK ? GM_CHUNK : n;                   // 32 frames at a time
        ...
        if (seq_playing && !seq_lock) {                              // 2. advance the clock
            acc += (float)k;
            while (acc >= spt && seq_playing) { acc -= spt; play_tick(); }
        }
        gm_render(l, r, k);                                          // 3. synthesize
        // 4. add the metronome click
        // 5. gain, soft clip, convert to 24-bit integers
    }
}
```

Read it as four stages, in that order, for each 32-frame chunk.

## 2. The clock: samples per tick

A tick is 1/48 of a quarter note. At tempo *T* BPM a quarter note lasts 60/*T* seconds, so one tick lasts 60/(*T* × 48) seconds, which at 44,100 samples a second is:

```c
static float samples_per_tick(void) { return GM_SR * 60.0f / ((float)S->tempo * (float)SEQ_PPQN); }
```

At 120 BPM that is 459.375 samples. It isn't a whole number, so the sequencer keeps a **fractional accumulator**:

- `acc` counts samples since the last tick.
- Each chunk adds its 32 frames to `acc`.
- While `acc >= spt`, subtract `spt` and play one tick.

The fractional part carries over, so over a long run the average tick length is exactly right. This is the same idea as Bresenham's line algorithm or a phase accumulator in an oscillator: never round each step, carry the error.

Two details:

- `start()` sets `acc = spt`, so the first tick plays on the very next chunk instead of one tick later.
- When the tempo changes, `song_param()` recomputes `spt` and clamps `acc` to it, so a sudden tempo jump can't trigger a burst of ticks.

**Resolution.** Ticks are checked once per 32-frame chunk, so a tick can be up to 32 samples (0.7 ms) late. That's inaudible, and it lets the engine compute envelopes once per chunk. If you ever need sample-accurate events, you'd split the chunk at the event.

## 3. Playing a tick

`play_tick()` does the following, in order.

### 3.1 The count-in

If `preroll` is non-zero, we're in the one-bar count-in before recording. Click on each beat (a louder click on the downbeat), count `preroll` down, and when it hits 0 send MIDI Start if clock out is on. Return without playing notes.

### 3.2 Looping

```c
if (cur >= reg_hi() || cur < reg_lo()) {   // past the loop: back to its top
    cur = reg_lo();
    tracks_off(-1);
    seek(cur);
}
```

The loop region is the whole song, or one bar when bar looping is on (`reg_lo()` / `reg_hi()`). At the end, all sounding notes are cut and every track's cursor is reset with `seek()`.

### 3.3 Two clocks: `cur` and `abs_t`

There are two tick counters, and understanding why is the key to this file:

- `cur` is the **position in the song**. It wraps when the loop wraps.
- `abs_t` is **ticks since PLAY**. It never wraps.

Note-offs are scheduled on `abs_t`: a note at `cur = 180` with length 24 ends at `abs_t + 24`. If they were scheduled on `cur`, a note that crossed the loop end would end at tick 204 in a 192-tick song, which never comes. Using a monotonic clock for durations and a wrapping clock for positions is a pattern you'll meet again in any looper.

### 3.4 Note-offs, then note-ons

```c
for (i = 0; i < NACT; i++)
    if (act[i].on && act[i].off <= abs_t)
        act_off(&act[i]);               // end what's due

for (t = 0; t < SEQ_NTRK; t++) {
    const seq_trk_t *k = &S->trk[t];
    uint32_t e = s + k->nev;
    int on = audible((int)t);
    while (pos[t] < e && S->ev[pos[t]].tick <= cur) {
        const seq_ev_t *ev = &S->ev[pos[t]];
        if (on && ev->tick == cur) {
            int n = out_note(k, ev->note);                       // apply transpose, clamp 0..127
            out3(0x90u | k->chan, (uint32_t)n, k->vel);          // note on
            act_add((int)t, k->chan, n, abs_t + ev->len);        // remember when it ends
        }
        pos[t]++;
    }
    s = e;
}
```

Offs before ons matters: a note ending and the same note starting on the same tick must produce off-then-on, not on-then-off (which would leave silence).

**Per-track cursors.** `pos[t]` is the index in `ev[]` of track `t`'s first note not yet played this pass. Because each track's notes are sorted by tick, the inner `while` only ever looks at the notes due now. Playing a tick costs O(notes at this tick), not O(all notes). `seek(tick)` resets the cursors with a linear scan; it's only called on start, loop, undo and edits.

Note the `ev->tick == cur` test inside `tick <= cur`. Notes *before* `cur` (which shouldn't happen, but can after an edit) are skipped silently rather than played late.

**Mute and solo.** `audible()` says: if any track is soloed, only soloed tracks play; otherwise all un-muted tracks play. Solo overrides mute. That's the convention in every DAW.

### 3.5 The active-note table

`act[96]` remembers every note the sequencer has started: track, channel, note, and the `abs_t` it ends at. `act_add()`:

1. If the same note on the same channel is already sounding, end it first. Two overlapping identical notes would otherwise leave the engine with one note-off for two note-ons.
2. Take a free slot. If there's none, **steal** the one that ends soonest (the smallest `off`), ending it first.

That's a fixed-size voice allocator with a stealing policy, a pattern you'll see again in the engine (Stage 7).

`tracks_off(t)` ends everything a track is playing (`-1` for all). It's called whenever something would otherwise leave a note hanging: stop, loop wrap, mute, channel or transpose change, erasing a track, undo.

### 3.6 Click and MIDI clock

On each beat (`cur % 48 == 0`) the metronome clicks, louder on the bar (`cur % 192 == 0`). MIDI clock is 24 pulses per quarter note, so with 48 ticks per quarter, a `0xF8` goes out every second tick.

Finally `seq_tick = cur` publishes the position for the screen, `last = cur` records it for recording (below), and `cur++`, `abs_t++`.

## 4. The output stage

After the engine renders, `seq_render` adds the click, a decaying sine:

```c
float c = click_amp * fm_sin_turns(click_ph);   // sine, phase in turns (0..1)
click_ph += click_inc;                          // 2,000 Hz (bar) or 1,500 Hz (beat)
click_amp *= 0.9985f;                           // exponential decay, halving about every 10 ms
```

Then it converts to the codec's format:

```c
out[2 * j] = (int32_t)(fm_tanhf(l[j] * gain) * 8300000.0f);
```

`tanh` is a **soft clipper**: linear for small signals, approaching ±1 smoothly for large ones, so an overloaded mix distorts gently instead of wrapping around. 8,300,000 is just under 2²³ (8,388,608), the full scale of a 24-bit sample. `gain` comes from the MASTER knob in Q12 fixed point (4096 = 1.0).

## 5. Starting and stopping

`start()` resets everything for a fresh pass: clears `act[]`, `cur = reg_lo()`, `last = none`, `abs_t = 0`, recomputes `spt`, seeks, re-applies every track's settings to the engine (in case MIDI in changed them), and sets `seq_playing`. If recording is armed it takes the undo snapshot and, with count-in on, sets `preroll = 192`.

`stop()` does the reverse: finishes any note being recorded (`rec_flush`), ends all notes, sends MIDI Stop, and clears the state flags.

## 6. Real-time recording

The problem: you press a key at some moment between ticks. Where does the note go, and how long is it?

### 6.1 On key down: `rec_on()`

Nothing is written yet, because the length isn't known. Instead the key's start is remembered in `pend[note]`, one slot per MIDI note:

```c
now_pos(&tick, &abs, &frac);       // last tick played + fraction of the way to the next
r = tick + (frac >= 0.5f);         // nearest tick
if (q > 1u)
    r = (r + q / 2u) / q * q;      // nearest quantize step
p->tick = (uint16_t)reg_wrap(r);   // where it will land
p->abs = abs;                      // and when it really started, for the length
p->frac = frac;
```

`now_pos()` works out the current position with sub-tick precision: `frac = acc / spt`, how far we are towards the next tick. `(r + q/2) / q * q` is the integer idiom for "round to the nearest multiple of q". Learn it.

If the key goes down during the count-in, the note is placed at the top of the loop, which is what a player means when they come in a fraction early.

### 6.2 On key up: `rec_off()`

```c
d = (float)(abs - p->abs) + (frac - p->frac);   // how long it was held, in ticks
len = d < 1.0f ? 1u : (uint32_t)(d + 0.5f);
ev_insert(p->trk, p->tick, note, len);
```

The start is quantized, the length is not: it's the time actually held. A note is written into the song only when it ends.

Why write on release? Because by then the playhead has moved past the note's start, so the note lands **behind** the playback position and won't play again immediately on top of what you're hearing live. The header comment states this as a design rule.

`rec_flush()` handles keys still held when playback stops or the selected track changes: it ends them as if released now.

### 6.3 Inserting without disturbing playback: `ev_insert()`

`ev_insert(t, tick, note, len)` finds the place in track `t` (after the notes with a smaller or equal tick), shifts everything after it up by one, and writes the note. If the same note is already at the same tick, it only updates the length. Now look at the cursor bookkeeping, the subtle part:

```c
for (k = t + 1; k < SEQ_NTRK; k++)
    pos[k]++;                       // later tracks' notes all moved up one index
if (i < pos[t] || (i == pos[t] && seq_playing &&
                   (last == 0xFFFFFFFFu || tick <= last + quant())))
    pos[t]++;                       // this track: skip it this pass
```

- Inserting shifts the whole array, so every later track's cursor must move by one, or they'd point one note too early and replay a note.
- If the new note is behind this track's cursor, the cursor moves too.
- If it's exactly at the cursor but quantized *slightly ahead* of the playhead (within one quantize step), the cursor still skips it. Otherwise a note you played a hair early, rounded forward to the next 1/16, would sound again a moment later from the sequencer. You heard it live already.

`ev_remove()` and `erase_track()` do the mirror-image bookkeeping. **Whenever you mutate an array that has live indices into it, fix every index.** That's the general lesson, and the source of many real bugs.

When the song is full (8,192 notes) `ev_insert` sets `seq_full` and drops the note; the UI shows it.

### 6.4 Undo for recording

`start()` snapshots if recording is armed, and `SC_REC` while already playing (punching in) snapshots too. So one undo removes one recording pass.

## 7. Step recording

With the sequencer stopped, SEQ enters step mode (`SC_STEP`). Now `rec_on` does something different:

```c
if (seq_step) {
    uint32_t sl = step_len();                       // one quantize step (1/16 if quantize is off)
    ev_insert(t, seq_step_tick, note, sl - sl / 8u);   // at the cursor, 7/8 of a step long
    step_held[(note >> 5) & 3] |= 1u << (note & 31);   // remember it's held
    step_any_note = 1;
    return;
}
```

- The note goes at the step cursor, 7/8 of a step long, so consecutive steps don't run into each other (a "gate" of 87.5 %).
- `step_held` is a **128-bit set** made of four 32-bit words: word `note >> 5`, bit `note & 31`. It tracks which keys are down.
- In `rec_off`, when the *last* key of a chord is released, the cursor moves on one step. So a chord is entered by holding several keys and letting go, and lands at one step.

`SC_STEP_REST` moves the cursor without a note (a rest). `SC_STEP_BACK` (`step_back()`) moves back one step and clears what's there. Note the modular arithmetic to wrap backwards inside the loop region without going negative with unsigned numbers:

```c
t0 = lo + (reg_wrap(seq_step_tick) - lo + len - sl % len) % len;
```

Adding `len` before subtracting keeps the value non-negative before the `%`.

## 8. Editing bars and steps

These run from commands the Bar view sends (Stage 5).

**Bar clear, copy, paste, delete.** `step_clear(t, t0, sl, note)` removes a track's notes starting in a tick range (optionally just one pitch); `bar_clear` calls it with one bar. `bar_copy` copies a bar's notes into `clip[]` with ticks **relative to the bar's start**, so `bar_paste` can drop them into any bar by adding that bar's start. `bar_delete` clears the bar in every track, then subtracts 192 from every later tick, so the bars after it move up, and reduces `bars`.

**Changing length: `step_len_add()`.** Notice the **two-pass** loop: pass 0 only checks whether any note would actually change; if so it takes the undo snapshot and breaks; pass 1 makes the changes. That way a knob turn that changes nothing (already at the minimum) doesn't destroy the undo copy.

**Coalesced undo.** Turning a knob sends many `SC_STEP_LEN` commands. One undo per detent would be useless. `step_undo(at)` / `step_mark(at)` take a snapshot only when the edit is at a different step, or when something else changed the song in between (detected by comparing `seq_changes` with the value saved at the last mark). A run of edits at one step is one undo. This is the same idea as a text editor merging consecutive keystrokes into one undo.

**Moving notes: `step_move()`.** Moves the picked notes of a step up or down in pitch, or earlier or later within their bar. Ideas worth studying:

- **All or nothing.** `seq_step_can_move()` checks every picked note first: still inside 0–127, still inside the bar, not landing on a note that stays. If any fails, nothing moves. Validating everything before mutating anything avoids half-applied edits.
- **Binary search.** `ev_find()` uses a lower-bound binary search on tick within the track, then a short linear scan for the pitch.
- **A spare field as a marker.** During a run of moves, the moved notes are marked by setting `rsv = 1`. The next move with the "go on" flag selects marked notes (`base = -1`), so if a moved note passes over another note, the run keeps to the original notes. The reserved byte from Stage 2 earns its keep.
- **Restoring order.** After a time move the track may be out of order, so it's re-sorted with an **insertion sort**, which is fast on nearly-sorted data and stable (equal ticks keep their order). Then the track's cursor is recomputed.
- **Audible feedback.** A pitch move plays the moved notes for 0.4 s (`prev_left` samples). `seq_render` counts that down per chunk and calls `preview_off()`.

## 9. What to take away

- Clock off the audio sample count with a fractional accumulator; never round each step.
- Use a wrapping clock for position and a monotonic one for durations.
- Per-track cursors into sorted lists make each tick O(events now).
- Process note-offs before note-ons on the same tick.
- A fixed active-note table with "same note: end first" and "full: steal soonest-ending".
- End sounding notes whenever their off-message could go astray.
- Record the start on key down, write the note on key up, quantize the start not the length.
- After inserting into an array with live cursors, fix every cursor.
- Validate the whole edit before applying any of it. Coalesce undo for continuous controls.

## 10. Exercises

1. At 90 BPM, how many samples per tick? How many ticks fire in one 256-frame audio block, on average?
2. Trace by hand: quantize 1/16 (12 ticks), playhead `last = 37`, `frac = 0.6`. You press a key. Which tick does the note land on? You release it at `last = 50`, `frac = 0.2`, having pressed at `abs` 37. What length is stored?
3. Why does `rec_off` cap the length at `seq_song_ticks()`?
4. Remove the `pos[k]++` loop from `ev_insert` in your head. Describe exactly what goes wrong during playback when you record a note on track 2 while track 5 has notes.
5. Why does `act_add` steal the voice with the smallest `off` rather than the oldest one? Is there a case where that's the wrong choice?
6. Write a tiny standalone sequencer in C: one track, an array of `(tick, note, len)`, a `render(n)` that advances a fractional clock and prints `ON`/`OFF` lines with the sample number. Loop it at 4 bars.
7. `step_len_add` uses two passes. Rewrite it in one pass that still never takes an unnecessary snapshot. Is it simpler?

Next stage: the host simulator and the tests, `host/gm_host.c` and `tests/`.

---

← [[Stage 2: The song's data model|Stage-2-The-songs-data-model]] · [[Contents|Home]] · [[Stage 4: The simulator and tests|Stage-4-The-simulator-and-tests]] →
