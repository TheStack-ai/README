# READ SEOUL — companion audio site

The free companion site for **READ SEOUL, Vol. 1** (Hangul & K-Culture Workbook, 108 pages).
Every QR code printed in the book points here:

```
https://thestack-ai.github.io/read-seoul/#s1   … #s8
```

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The whole app: route map, ten stations, stroke diagrams, quiz. One file, no external fonts or scripts. |
| `audio/*.mp3` | 95 native Korean recordings — 40 letters (example word), 7 batchim, 48 phrases. |
| `audio/index.json` | The manifest the build reads (id → file, text, romanisation, seconds). |

If a browser cannot play an mp3, the page falls back to the device's Korean speech voice.

## How it is made

Everything is generated from one source of truth in `side-income/book-01/`:

```bash
python3 gen_audio.py        # records the mp3 set (speech command, ko-kr-assistant-3)
python3 build_webapp.py     # writes webapp/index.html
bash  deploy_pages.sh       # copies webapp/* here and pushes
```

The stroke diagrams on the site are drawn from the same vector coordinates as the
stroke-order arrows in the printed book, so a letter can never look different in the
two places.

## License

Text, letterforms and audio: © 2026 READ SEOUL STUDIO. The page is published so that
buyers of the book can hear the pronunciation; it is not an open-source release.
