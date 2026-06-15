# Excel AI Agent — Test Evidence Portfolio

Static portfolio report (14 pages) with before/after test screenshots.

## What's included

```
index.html                  ← opens automatically on GitHub Pages
portfolio-excel-agent.html  ← same file, original name
report-screenshots/         ← 20 PNGs (tests 01–10, before + after)
.nojekyll                   ← required for GitHub Pages
```

No build step, no API keys, no dependencies. Fonts load from Google Fonts (internet required for typography).

## Upload to GitHub

### Option A — Drag and drop (easiest)

1. Create a new repository on GitHub (e.g. `excel-agent-portfolio`).
2. On the repo page, click **Add file → Upload files**.
3. Upload **everything** in this folder (not the zip itself):
   - `index.html`
   - `portfolio-excel-agent.html`
   - `report-screenshots/` (entire folder with all subfolders)
   - `.nojekyll`
4. Commit with message: `Add portfolio report`.

### Option B — Git CLI

```bash
cd excel-agent-portfolio-github
git init
git add .
git commit -m "Add Excel AI Agent portfolio report"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

## Enable GitHub Pages (optional — live URL)

1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **/ (root)**
4. Save

Your report will be live at:

`https://YOUR_USERNAME.github.io/YOUR_REPO/`

(`index.html` loads automatically.)

## Local preview

Open `index.html` or `portfolio-excel-agent.html` in any browser. Keep `report-screenshots/` in the same directory.

## Notes

- Do **not** upload only the HTML file — images are relative paths under `report-screenshots/`.
- `.nojekyll` prevents GitHub from ignoring folders that start with `_` (not used here, but safe to keep).
