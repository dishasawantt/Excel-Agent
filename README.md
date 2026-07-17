# Excel AI Agent — Test Evidence Portfolio

Static portfolio report (14 pages) with before/after test screenshots.

## What's included

```
index.html            ← GitHub Pages entry point
report-screenshots/   ← 20 PNGs (tests 01–10, before + after)
.nojekyll             ← required for GitHub Pages
```

No build step, no API keys, no dependencies. Fonts load from Google Fonts (internet required for typography).

## Local preview

Open `index.html` in any browser. Keep `report-screenshots/` in the same directory.

## GitHub Pages

1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch** → **main** / **/ (root)**
3. Live at: `https://dishasawantt.github.io/excel-agent/`

## Notes

- Do **not** upload only the HTML file — images use relative paths under `report-screenshots/`.
- `.nojekyll` prevents GitHub from ignoring folders that start with `_`.
