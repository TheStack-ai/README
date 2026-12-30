# READ SEOUL — companion audio site

The free companion site for **READ SEOUL, Vol. 1** (Hangul & K-Culture Workbook, 108 pages).
Every QR code printed in the book points here:

```
https://thestack-ai.github.io/README/#s1   … #s9
```

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The whole app in one file: route map, stations S1–S9, stroke diagrams, quiz. It loads three web fonts (Pretendard from jsDelivr; Space Grotesk and IBM Plex Mono from Google Fonts) and falls back to the phone's own fonts. |
| `audio/*.mp3` | 95 clips of a synthetic voice reading standard Korean: 40 letters (one example word each), 7 batchim, 48 phrases. |
| `audio/index.json` | What each clip says (id → file, text, romanization, English). |
| `downloads/*.apkg`, `downloads/*.tsv` | The same review cards for Anki and as a plain list: Vol. 2 (371 cards) and Vol. 3 (354 cards). |

If a browser cannot play an mp3, the page falls back to the device's Korean speech voice.

## How it stays the same as the book

Letters, phrases, signs and stroke coordinates come from the manuscript of the printed book.
They sit on one line of `index.html` (`const DATA = …`), which a script writes from the manuscript,
so do not edit that line by hand. The script and the checks that compare this site with the
printed PDF are kept with the book files, not in this repository.

## License

Text and letterforms: © 2026 READ SEOUL STUDIO. The audio is machine-generated speech, made with
Supertonic 3 by Supertone Inc. (OpenRAIL-M). The page is published so that
buyers of the book can hear the pronunciation; it is not an open-source release.
