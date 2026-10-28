How a song is held in memory, how the UI changes it, and how it becomes bytes in flash and comes back. Files: `firmware/src/dsp/seq.h` (all of it), `firmware/src/dsp/seq.c` lines 1–300 and `exec()` near the end, `firmware/src/app/settings.c` (the slot functions).

By the end you should be able to design a compact, validated binary format for structured data and write its encoder and decoder.

## 1. The vocabulary

Read the header comment at the top of `seq.h` first. The model:

- A **song** is a loop of 1–128 bars of 4/4, at 30–300 BPM.
- Time is counted in **ticks**: `SEQ_PPQN = 48` ticks per quarter note, so `SEQ_BAR = 192` ticks per bar. 48 divides by 2, 3, 4, 6, 8, 12, 16, so straight and triplet subdivisions all land on whole ticks. That's why MIDI files often use 48, 96 or 480.
- A song has **16 tracks**. Each track plays on one of 16 MIDI channels and has a program (instrument), volume, pan, reverb, velocity, transpose, mute and solo.
- A **note** (`seq_ev_t`) is just `(tick, note, len)`. No velocity per note: every note of a track plays at the track's velocity. That's a deliberate simplification that saves a byte per note and matches how the panel's keys work (they aren't velocity-sensitive).

## 2. The structs

```c
typedef struct {
    uint16_t tick;     // 0 .. bars*192 - 1
    uint16_t len;      // ticks, >= 1
    uint8_t note, rsv;
} seq_ev_t;            // 6 bytes

typedef struct {
    uint8_t chan, prog, vol, pan, rev, vel, mute, solo;
    int8_t transpose;
    uint8_t rsv;
    uint16_t nev;      // how many of ev[] belong to this track
} seq_trk_t;           // 12 bytes

typedef struct {
    uint16_t tempo;
    uint8_t bars, quant;
    uint8_t rsv[4];
    seq_trk_t trk[16];
    uint16_t nev, rsv2;   // notes in all tracks
    seq_ev_t ev[8192];    // by track, then by tick
} song_t;
```

Things to notice:

**Fields are ordered and padded on purpose.** `rsv` bytes fill what would otherwise be compiler padding, so the layout is explicit and the same on every compiler. `seq_ev_t` is exactly 6 bytes, `seq_trk_t` exactly 12. Reserved fields also leave room for a later version.

**One flat array of notes, not a list per track.** All 8,192 notes live in `ev[]`. Track 0's notes come first, then track 1's, and so on, each track's notes sorted by tick. To find track `t`'s notes you add up the `nev` of the tracks before it:

```c
static uint32_t trk_start(int t)
{
    uint32_t i, k = 0;
    for (i = 0; i < (uint32_t)t; i++)
        k += S->trk[i].nev;
    return k;
}
```

Why not 16 separate arrays? Because the 8,192-note budget is **shared**: one track can use 8,000 notes while the others use 12 each. With fixed per-track arrays you'd have to split the budget in advance. And why not a linked list or `malloc`? No heap, no fragmentation, no pointers to go stale, and the whole song can be copied with one loop (which is how undo works, see below). The cost is that inserting a note shifts everything after it (`ev_insert` in Stage 3). With at most 8,192 six-byte entries that's a \~49 KB move in the worst case, acceptable here.

This "flat array partitioned by counts" layout is the same idea as CSR (compressed sparse row) storage in numeric code. It's worth having in your toolbox.

**The size in RAM.** The header (everything before `ev`) is 204 bytes; the notes are 49,152 bytes. `SONG_HEAD_BYTES` uses `offsetof(song_t, ev)` to compute it, and `song_ram_bytes(s)` gives the bytes actually in use: header plus `nev * 6`. Copies only touch the used part.

**Where it lives.** `seq.c` declares:

```c
song_t seq_song GM_POOL;          // the song
static song_t undo GM_POOL;       // the undo copy
static seq_ev_t clip[SEQ_CLIP] GM_POOL;   // the bar clipboard
```

`GM_POOL` puts them in the big `.pool` RAM region you met in Stage 1. Two full songs plus a clipboard is about 105 KB, more than the whole 96 KB main RAM.

## 3. Defaults

`song_defaults()` zeroes the whole struct byte by byte (no `memset`: the DSP units don't link the libc) and fills in: 120 BPM, 4 bars, quantize 1/16, track *i* on channel *i*, a different instrument per track from `DEF_PROG[]`, volume 100, pan 64 (centre), reverb 40, velocity 100. Track 10 lands on channel 10 (index 9), the GM drum channel, so the default song has a drum track.

**Always build a fresh object from defaults before filling it.** `song_parse()` calls `song_defaults(s)` first, so any field the stream doesn't set has a sane value.

## 4. Changing the song: the command set

Remember the rule from Stage 1: only the audio interrupt changes the song. The main loop posts commands. The command list is the `enum` in `seq.h` (`SC_NOTE_ON`, `SC_PLAY`, `SC_TRK`, `SC_BAR_DELETE`, …). Each command is a small fixed record:

```c
typedef struct { uint8_t op, a, b, c; int32_t w; } cmd_t;   // 8 bytes
```

Four small fields and one wide one cover every command. For example `SC_TRK` uses `a` = track, `b` = which parameter (`TP_VOL`, `TP_PAN`, …), `w` = the value. `SC_BAR_PASTE` uses `a` = track, `w` = bar. The header documents each command's field meanings next to its name. Read that enum carefully: it is the sequencer's whole public API.

On the other side, `exec()` (near the end of `seq.c`) is one `switch` over `op`. That's the classic **command pattern** in C: a tagged record and a dispatcher. Benefits here:

- The main loop never touches the song, so there are no races.
- Commands are applied in order, between audio blocks, so the song never changes halfway through rendering.
- It's trivially testable: the host tests post commands and check the song.

**Every setter validates.** Look at `track_param()` and `song_param()`:

```c
case TP_VOL:
    k->vol = (uint8_t)fm_clampf((float)v, 0.0f, 127.0f);
    out3(0xB0u | k->chan, 7, k->vol);      // tell the engine (CC7 = volume)
    break;
```

The value is clamped, stored, and immediately sent to the engine as the matching MIDI message, so the sound follows the model. `changed()` then increments `seq_changes`, a counter the UI compares with its value at the last save to know if the song is "dirty". A counter is better than a boolean flag here: the UI can remember "the count when I saved" without the sequencer having to know anything about saving.

Some setters have side effects you must not forget: changing a track's channel or transpose first calls `tracks_off(t)` to end the notes it's playing. Otherwise a note-off would later go to the wrong channel or pitch and the note would hang forever. **Whenever you change the mapping that a future "off" message depends on, end what's sounding first.**

## 5. Undo: copy the whole song

One level of undo, implemented in the bluntest way possible:

```c
static void snapshot(void)        // before a recording pass or an edit
{
    copy_song(&undo, S);
    seq_undo_ok = 1;
}
```

and `SC_UNDO` **swaps** the two songs word by word, which makes "undo again" a redo for free. `copy_song` copies only `song_ram_bytes(s)`, in 32-bit words, with a last 16-bit copy if the size isn't a multiple of 4. Each editing command decides whether to snapshot: `SC_ERASE`, `SC_BAR_CLEAR`, `SC_BAR_PASTE` and so on do, `SC_BAR_COPY` doesn't (it doesn't change the song).

For a design with a fixed memory budget and "undo the last thing", a snapshot is simpler and more robust than recording inverse operations. When you need multi-level undo, the usual next step is the command pattern again, with an `undo()` per command.

## 6. The byte stream: from struct to flash

In RAM a note takes 6 bytes. In flash, space is precious (the 64 song slots share 284 KB), so the song is **serialised** into a compact stream. Read the format comment above `wr_t` in `seq.c`:

```
format byte (SONG_FORMAT = 2)
tempo (2 bytes, low first), bars, quantize
16 × track settings: chan, prog, vol, pan, rev, vel, mute|solo<<1, transpose
16 × track notes:
    count (VLQ)
    each note: delta ticks since the previous note (VLQ),
               note | 0x80 if its length equals the previous note's,
               length (VLQ), only if it differs
```

### 6.1 Variable-length quantities (VLQ)

MIDI's trick for small numbers: 7 bits per byte, the most significant group first, bit 7 set on every byte except the last.

| Value | Binary | Bytes |
| --- | --- | --- |
| 0 | 0 | `00` |
| 12 | 1100 | `0C` |
| 127 | 111 1111 | `7F` |
| 128 | 1 000 0000 | `81 00` |
| 200 | 1 100 1000 | `81 48` |
| 192 (one bar) | 1 100 0000 | `81 40` |

The encoder:

```c
static void put_vlq(wr_t *w, uint32_t v)
{
    uint8_t b[5];
    int k = 0;
    do
        b[k++] = (uint8_t)(v & 127u);   // low 7 bits first, into a temp
    while ((v >>= 7) != 0);
    while (k--)
        put(w, b[k] | (k ? 128u : 0u)); // emit high group first; continuation bit on all but last
}
```

The `do ... while` guarantees that 0 still writes one byte. The groups are produced low-first and emitted reversed.

### 6.2 Delta encoding

Storing each note's absolute tick would need values up to 24,575 (2 bytes as VLQ, often 3). Storing the **difference from the previous note** keeps most values small, often a single byte, because notes are close together. Chords are a delta of 0. This is the same idea as delta compression in time series, and it's why the notes must be sorted by tick.

### 6.3 "Running length"

Notes in a phrase often have the same length. Instead of repeating it, the high bit of the note byte (free, since MIDI notes are 0–127) says "same length as the note before". That's directly modelled on MIDI's *running status*. Using spare bits in a byte you're already writing costs nothing.

### 6.4 A worked example

Track 0 holds two notes, C4 (60) at tick 0 for 12 ticks, and E4 (64) at tick 12 for 12 ticks. Every other track is empty.

```
02                        format
78 00                     tempo 120, low byte first
04 04                     4 bars, quantize index 4 (1/16)
00 00 64 40 28 64 00 00   track 0 settings: chan 0, prog 0, vol 100, pan 64, rev 40, vel 100, flags, transpose
...                       15 more tracks x 8 bytes
02                        track 0: 2 notes
00 3C 0C                    delta 0, note 60 (bit 7 clear: a length follows), length 12
0C C0                       delta 12, note 64 | 0x80 = C0 (same length as before, none written)
00 x 15                   tracks 1-15: 0 notes each
```

The whole song is 5 + 128 + 1 + 5 + 15 = 154 bytes. The two notes themselves take 5 bytes, 2.5 bytes a note, against 6 in RAM.

### 6.5 One function, three jobs

Look at how `song_stream` writes:

```c
typedef struct { uint8_t *d; uint32_t from, n, i; } wr_t;

static void put(wr_t *w, uint32_t b)
{
    if (w->d && w->i >= w->from && w->i - w->from < w->n)
        w->d[w->i - w->from] = (uint8_t)b;
    w->i++;              // always count
}
```

`put` always counts bytes, but only stores the ones that fall into the window `[from, from + n)`, and only if there is a destination. So:

- `song_stream(s, 0, 0, 0)` returns the total length without writing (`song_bytes()`).
- `song_stream(s, buf, 4064, 4064)` writes the *second* 4,064-byte chunk.
- Storage can ask for one flash sector's worth at a time, through a callback, without the whole stream ever existing in RAM.

Re-running the encoder for each chunk costs a little CPU but saves a 30 KB buffer. That's the right trade on a small device, and it means there is **one** encoder, so the length and the bytes can never disagree. Look at `song_fill()` and `song_save_slot()` in `settings.c` to see it used.

## 7. Parsing: trust nothing

`song_parse(s, get)` takes a function that returns the next byte, or `-1` at the end, or `< -1` on a read error. Reading through a callback means the same parser reads from flash (`plat_song_getc`), from a SysEx message from the web editor (`link.c`), or from a test buffer.

The parser is strict:

1. `get8()` records any read error in a sticky flag `rd_bad` and returns 0 from then on, so the code can read a whole block of fields and check once, rather than after every byte. That's a nice pattern for keeping parsers readable.
2. `get_vlq()` refuses more than 3 bytes (21 bits). Nothing in a song needs more, so a longer number means corruption.
3. Every field is range-checked: tempo 30–300, bars 1–128, quantize index, channel ≤ 15, program ≤ 127, velocity 1–127, flags ≤ 3, transpose ±24.
4. The note count of each track must fit in the space left: `if (ne > SEQ_MAXEV - e) return -1;`. This is the check that stops a corrupted file from writing past the end of `ev[]`. Note how it's written as a subtraction on the trusted side, so it can't overflow.
5. Each note's tick and length are checked.
6. At the end, `rd() != -1` rejects trailing bytes: the stream must be consumed exactly.

If anything fails, the function returns `-1` and the caller restores a known good state. `song_load_slot()` falls back to `song_defaults()`. `seq_import()` (for songs arriving over USB) first copies the current song to `undo`, parses into the live song, and on failure copies it back:

```c
int seq_import(int (*get)(void))
{
    copy_song(&undo, S);
    if (song_parse(S, get) != 0) {
        copy_song(S, &undo);   // nothing changed
        seq_undo_ok = 0;
        return -1;
    }
    seq_undo_ok = 1;           // and the old song is one undo away
    ...
}
```

**Rule: a parser of external data validates every field, bounds every count against the space left, and leaves no partial result on failure.**

### Versioning

The first byte is `SONG_FORMAT` (currently 2). A parser that sees another value refuses. The settings object does the same with `SET_MAGIC` and `SET_FORMAT` in `app.h`. If you ever extend a format, bump the version and decide whether the new parser also accepts the old one.

## 8. Where the stream goes

The sequencer doesn't know about flash. The flow:

```
save:  ui.c → song_save_slot()  [settings.c]
          → plat_song_save(slot, song_bytes(), song_fill, info)   [storage, Stage 6]
               → song_fill(dst, from, n) → song_stream(&seq_song, dst, from, n)
load:  song_load_slot() → plat_song_open(slot) → song_parse(&seq_song, plat_song_getc)
```

Both run with `seq_lock` set, because they touch `seq_song` directly from the main loop. After a load the main loop posts `SC_APPLY`, which re-sends every track's program, volume, pan and reverb to the engine (`apply_all()`), seeks the playback position, and recomputes the tempo.

One subtle detail in `apply_all()`: it walks the tracks **from 15 down to 0**. Several tracks can share a channel, and the engine has one program per channel, so the last one applied wins. Going backwards makes the lowest-numbered track win, a deterministic rule users can understand.

## 9. What to take away

- Pick a time unit that divides evenly by every subdivision you need (48 PPQN).
- A flat, preallocated array partitioned by per-owner counts shares a budget without a heap.
- Make struct layout explicit with reserved fields.
- Route all mutation through a command dispatcher; clamp in the setter; bump a change counter.
- When remapping what a future "off" depends on, end what's sounding first.
- Undo by snapshot and swap is simple and gives you redo.
- For storage, separate the RAM layout from the byte format. Use VLQ, deltas, and spare bits.
- Write one encoder that can count, window, or write.
- Parse defensively: sticky errors, range checks, bounds against space left, exact length, no partial results, a version byte.

## 10. Exercises

1. Encode by hand a track with three notes: D4 (62) at tick 0 length 48, F4 (65) at tick 48 length 48, and A4 (69) at tick 240 length 24. How many bytes is the track's part?
2. Why does `song_parse` check `ne > SEQ_MAXEV - e` rather than `e + ne > SEQ_MAXEV`? (Both look the same. Think about what types they are and whether either side could overflow.)
3. `song_stream` has `v->tick >= prev ? v->tick - prev : 0u`. When could a tick be smaller than the previous one, and what would happen to the song if the guard weren't there?
4. Add a per-note velocity to the format (on paper). What would you change in `seq_ev_t`, the stream, `SONG_FORMAT`, and the parser? How would you keep old songs loading?
5. Write `put_vlq` and `get_vlq` yourself in a small standalone C file, and round-trip the values 0, 127, 128, 16383, 16384.
6. `copy_song` copies 32-bit words, then maybe one 16-bit word. Why can the size be odd in 16-bit units but never odd in bytes?

Next stage: playback and recording, the rest of `seq.c`.

---

← [[Stage 1: The skeleton|Stage-1-The-skeleton]] · [[Contents|Home]] · [[Stage 3: Playback and recording|Stage-3-Playback-and-recording]] →
