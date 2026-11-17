# Site build

This folder is what GitHub Pages serves (Settings → Pages → `main` / `docs`).

- `index.html` — page shell · `styles.css` — theme · `app.js` — nav/search/quiz/progress
- `timer.js` — the **30-minute pace timer** (five 6-minute steps; edit `STEPS` in `timer.js`)
- `content.js` — **generated** by `build.py` from `../course/*.md` + `../course/quizzes.json`

```bash
cd docs && python3 build.py     # needs the markdown package
```

No images: this course is text/technique based, built from the source paper.

## Source material

`../source/material-extracted.md` holds the verbatim OCR of all nine photographs of
the marked paper, so every claim in the course can be traced back to it.

## Design note

Quiz-only, section by section — technique taught against the paper's own passages,
questions and marking corrections. No writing tasks.

## Progress store

`localStorage` key `paper-a.progress.v2` — validated and normalised on import.

## Audit test

```bash
node tests/progress-audit.mjs                                    # live site
node tests/progress-audit.mjs http://127.0.0.1:8966/index.html   # local
```
