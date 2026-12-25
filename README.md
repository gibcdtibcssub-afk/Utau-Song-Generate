# MIDI + Lyrics Generator

A browser-based tool for generating melodies with syllable-by-syllable lyrics in UTAU / Vocaloid style. It creates a melody from a text corpus using Markov chains, lets you edit the result on a piano roll, and exports a Standard MIDI File with embedded lyric events.

---

## Features

- **Melody generation** — scale-aware random walk over a chosen key, mode, octave, and range
- **Lyric generation** — three generators: Markov chain (2-gram), N-gram (order 3), and fixed A-B-A-B template patterns
- **Kana / Romaji support** — automatic conversion between hiragana and romaji, with optional word splitting into syllables
- **Editable piano roll** — drag to move notes, drag the right edge to resize, double-click to add, right-click or press Delete to remove, click to select
- **Playback** — built-in Web Audio piano preview with transport controls and a live time readout
- **MIDI export** — Standard MIDI File (format 1, PPQ 480) with UTF-8 lyric meta events, one note = one syllable
- **Style presets** — Lo-fi, Ballad, Rap, Pop, Rock, EDM affect note density and staccato

---

## How to use

1. **Pick a song style** — Lo-fi, Ballad, Rap, Pop, Rock, or EDM. This affects note density and staccato.
2. **Choose a lyric format** — Kana (hiragana) or Romaji.
3. **Set the parameters** — duration (5–300 s), mode (major/minor), BPM (40–240), key root (C–B), melody octave (3/4/5), note range in semitones (5–24), and pause between lines in beats (0–8, step 0.25).
4. **Toggle syllable options** — *Insert space between syllables* and *Split words into syllables (kana)*.
5. **Write or generate lyrics** — type your own text in the textarea (one phrase per line, syllables separated by spaces), or use one of the three generators:
   - **Generate: Markov (2-gram)** — random syllable chains, looser output
   - **Generate: N-gram (3)** — tighter, more repetitive output
   - **Generate: Templates** — fixed A-B-A-B phrase patterns built from your text (or the built-in fragments if your text has fewer than 4 lines)
6. **Press Build project** — converts the text into syllables, generates a melody (one note per syllable), applies the style's density/staccato factors, trims to the requested duration, and draws the result on the piano roll.
7. **Edit the piano roll** — drag notes to move them in time and pitch (pitch snaps to the scale), drag the right edge to change duration, double-click an empty area to add a note, right-click a note to delete it, click to select (Delete/Backspace also removes the selection). The editor bar shows the selected note's pitch, syllable, start beat, and length.
8. **Play / Stop** — preview the result with the built-in piano synth; the playhead moves across the roll and the time readout updates.
9. **Save as MIDI** — export a `.mid` file with lyric events. It can be imported into UTAU, Vocaloid, or any DAW that supports lyric meta events.

> The generator inserts a pause between text lines. Each note carries exactly one syllable as its lyric. Notes are sorted by start time before export.

---

## How the generators work

### Text generators

**Markov (2-gram) and N-gram (3)** are syllable-level Markov chains with order 2 and order 3 respectively.

- The current textarea contents are used as the corpus; if empty, the built-in romaji corpus is used. The corpus is converted to the selected format (romaji stays as-is; kana mode converts each romaji token to hiragana).
- The corpus is split into syllable tokens and a transition table is built: for every n consecutive tokens, the model records which token follows.
- A random starting point is chosen, then the chain walks forward, sampling the next token from the recorded options until the line reaches its target length (5–8 syllables).
- Each line is generated independently; the number of lines is `max(4, round(duration / 3))`, then lines are joined into a poem and written back into the textarea.

**Templates (A-B-A-B)** picks phrases from your text (or from built-in fragments if your text has fewer than 4 lines) and arranges them in a repeating A-B-A-B pattern for the requested number of lines. This gives a more structured, song-like result than the Markov generators.

**Limitations:**
- The Markov models only learn local transitions (2 or 3 tokens of context). They have no concept of grammar, meaning, or long-range structure — lines are locally plausible but semantically random.
- If a token context has no recorded continuation, the chain stops early and the line is padded with random tokens from the corpus.
- The N-gram (order 3) model is tighter and more repetitive than the 2-gram; it can get stuck in short loops with small corpora.
- Output quality depends heavily on corpus size and variety. The built-in corpus is small, so repetition is common — feeding your own longer text into the textarea gives noticeably better results.
- There is no rhyme, meter, or theme tracking — the "poem" is a sequence of syllable chains, not a coherent lyric.
- The template generator does not check syllable counts or stress; it only arranges lines.

### Melody generator

The melody is a **constrained random walk over the selected scale**.

- A scale is built from the chosen root, mode, and octave, limited by the note range in semitones.
- Starting from the middle of the scale, each note moves by a small step (−2 to +2 scale degrees), clamped to the scale bounds.
- Rhythm is phrase-based: every 4th note gets a longer duration (1.0 beat), the first note of a phrase gets 0.75 beat, and the rest are randomly 0.5 or 0.75 beat.
- The song style then scales note durations (density and staccato factors): e.g. Rap is denser and more staccato, Ballad is sparser and longer.
- A pause (`lineGap` beats) is inserted between text lines.
- After generation, notes beyond the requested duration (`duration × BPM / 60` beats) are trimmed.

**Limitations:**
- The melody has no harmonic context — there are no chords, no bass line, and no functional harmony. It stays in key but does not "resolve" or follow chord progressions.
- The random walk is memoryless beyond the previous note, so melodic motifs and repetition are not intentional.
- Rhythm is derived from phrase position, not from the text — syllable stress and natural speech rhythm are not modeled.
- Very short note ranges or extreme octaves can make the walk clamp frequently, producing repetitive pitch patterns.
- The style presets only rescale durations; they do not change pitch selection or phrase structure.

---

## MIDI export details

- Standard MIDI File, **format 1**, **PPQ 480**
- Track 0: tempo meta event and end-of-track
- Track 1: lyric meta events (`FF 05`), note-on (`90`), note-off (`80`)
- Lyrics are encoded as **UTF-8** bytes, so kana syllables are preserved correctly
- One note = one syllable; the lyric event is placed at the note's start tick
- Notes are sorted by start time before export; velocity is fixed at 90

---

## License

**Custom license.**

- **Generated MIDI files are CC0** — you can use, modify, and distribute any `.mid` file produced by this tool for any purpose, with no restrictions.
- **The source code itself may not be used** without permission. If you want to use the code (in a project, a fork, a derivative work, etc.), please open an issue on this repository to request permission.

---

## Author

**KimiNoNamida**

---

## Notes

- Everything runs client-side; no data is sent anywhere.
- The piano roll and playback are intended as a quick preview, not a full DAW.
- The built-in corpus is deliberately small and is meant as a starting point — paste your own text for better lyrics.
- The page loads with a demo project already built (8 lines, romaji, Markov 2-gram) so you can hear and edit something immediately.
