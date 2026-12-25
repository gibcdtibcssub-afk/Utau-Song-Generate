# MIDI + Lyrics Generator

A browser-based tool for generating melodies with syllable-by-syllable lyrics in UTAU / Vocaloid style. It creates a melody from a text corpus using Markov chains, lets you edit the result on a piano roll, and exports a Standard MIDI File with embedded lyric events.

---

## Features

- **Melody generation** — scale-aware random walk over a chosen key, mode, octave, and range
- **Lyric generation** — syllable-level Markov chain (n=2) trained on built-in corpora or your own text
- **Kana / Romaji support** — automatic conversion between hiragana and romaji
- **Editable piano roll** — drag to move notes, drag the right edge to resize, double-click or press Delete to remove
- **Playback** — built-in Web Audio piano preview
- **MIDI export** — Standard MIDI File (format 1, PPQ 480) with UTF-8 lyric meta events, one note = one syllable

---

## How to use

1. **Pick a song style** — Lo-fi, Ballad, Rap, Pop, Rock, or EDM. This affects note density and staccato.
2. **Choose a lyric format** — Kana (hiragana) or Romaji.
3. **Choose a text corpus** — City/Night, Nature/Seasons, Love/Longing, Dream/Journey, or Melancholy/Rain. Used by the Markov generator.
4. **Set the parameters** — duration, mode (major/minor), BPM, key root, melody octave, note range in semitones, and pause between lines.
5. **Write or generate lyrics** — type your own text in the textarea (one phrase per line, syllables separated by spaces), or press **Generate (Markov)** to create a poem from the selected corpus.
6. **Press Build project** — converts the text into syllables, generates a melody (one note per syllable), and draws it on the piano roll.
7. **Edit the piano roll** — drag notes to move them in time and pitch, drag the right edge to change duration, double-click or press Delete to remove a note.
8. **Play** — preview the result with the built-in piano synth.
9. **Save as MIDI** — export a `.mid` file with lyric events. It can be imported into UTAU, Vocaloid, or any DAW that supports lyric meta events.

> The generator inserts a pause between text lines. Each note carries exactly one syllable as its lyric.

---

## How the generators work

### Text generator (Markov chain)

The lyric generator is a **syllable-level Markov chain with n = 2** (a bigram model).

- The selected corpus (or your own text) is split into syllable tokens. If kana mode is selected, romaji tokens are converted to hiragana first.
- A transition table is built: for every pair of consecutive tokens, the model records which token follows.
- A random starting point is chosen, then the chain walks forward, sampling the next token from the recorded options until the line reaches its target length (5–8 syllables).
- Each line is generated independently, then lines are joined into a poem.

**Limitations:**
- The model only learns local transitions (two tokens of context). It has no concept of grammar, meaning, or long-range structure — lines are locally plausible but semantically random.
- If a token pair has no recorded continuation, the chain stops early and the line is padded with random tokens from the corpus.
- The output quality depends heavily on the corpus size and variety. The built-in corpora are small (about 20 lines each), so repetition is common. Feeding your own longer text into the textarea gives noticeably better results.
- There is no rhyme, meter, or theme tracking — the "poem" is a sequence of syllable chains, not a coherent lyric.

### Melody generator

The melody is a **constrained random walk over the selected scale**.

- A scale is built from the chosen root, mode, and octave, limited by the note range in semitones.
- Starting from the middle of the scale, each note moves by a small step (−2 to +2 scale degrees), clamped to the scale bounds.
- Rhythm is phrase-based: every 4th note gets a longer duration (1.0 beat), the first note of a phrase gets 0.75 beat, and the rest are randomly 0.5 or 0.75 beat.
- The song style then scales note durations (density and staccato factors).
- A pause is inserted between text lines.

**Limitations:**
- The melody has no harmonic context — there are no chords, no bass line, and no functional harmony. It stays in key but does not "resolve" or follow chord progressions.
- The random walk is memoryless beyond the previous note, so melodic motifs and repetition are not intentional.
- Rhythm is derived from phrase position, not from the text — syllable stress and natural speech rhythm are not modeled.
- Very short note ranges or extreme octaves can make the walk clamp frequently, producing repetitive pitch patterns.

---

## MIDI export details

- Standard MIDI File, **format 1**, **PPQ 480**
- Track 0: tempo meta event and end-of-track
- Track 1: lyric meta events (`FF 05`), note-on (`90`), note-off (`80`)
- Lyrics are encoded as **UTF-8** bytes, so kana syllables are preserved correctly
- One note = one syllable; the lyric event is placed at the note's start tick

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
- The built-in corpora are deliberately small and are meant as a starting point — paste your own text for better lyrics.
