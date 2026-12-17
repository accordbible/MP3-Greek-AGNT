# MP3-Greek-OGNT

Verse-by-verse Bible audio dataset in MP3 format with Greek narration for the **Open Greek New Testament (OGNT)** — word-level and lexeme-level audio.

## Dataset Overview

- **Text:** Open Greek New Testament (OGNT; books 40–66 of the accordbible numbering)
- **Language / Voice:** Greek (`el-GR-NestorasNeural`)
- **Coverage:** 27 books, 260 chapters, 7,941 verses
- **Audio:** 276,026 MP3 files: 138,013 word audio files plus 138,013 lexeme audio files (`lex_` prefixed), one per word position — every word of the Greek NT in running order, with the lexeme (dictionary headword) form alongside it
- **Archives:** 55 `.zip` files (~2.97 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter, one word MP3 per word position, and one lexeme MP3 per word position:

```text
<book>_<chapter>/OGNT_<book>_<chapter>_<verse>_<word_id>.mp3
<book>_<chapter>/lex_OGNT_<book>_<chapter>_<verse>_<word_id>.mp3
```

For example, the first words of Matthew 1 are stored at:

```text
1_1/OGNT_40_1_1_1.mp3
1_1/lex_OGNT_40_1_1_1.mp3
```

Zip filenames pair the LXX/NT-style book numbers with the book name, followed by the chapter range when a book is split, e.g. `42_Luke_1-4.zip`, `51_Colossians.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio_greek_word_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_greek_word_edge.py)
- **Speech Model:** Microsoft Edge TTS (`edge-tts`), voice `el-GR-NestorasNeural`
- **Encoding:** `edge-tts` streams MP3 audio directly; each word/lexeme is written as its own `.mp3` file
- **Source Text:** The `Word` and `Lexeme` columns of the morphology table (books 40–66) in `morphology.sqlite`; unique words/lexemes are synthesized once into a cache and copied to each target position. Polytonic Greek is normalized to monotonic before synthesis (with archaic-letter fallbacks) so the voice reads words out rather than spelling them letter-by-letter

## License

<a href="https://github.com/accordbible/MP3-Greek-OGNT">MP3-Greek-OGNT</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
