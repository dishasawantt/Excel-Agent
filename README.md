<div align="center">

# 📊 Excel AI Agent — Test Evidence Portfolio

### A polished, 14-page static report documenting an AI spreadsheet agent across 10 real tasks — each with before/after screenshots, methodology, and verified results.

[![Live Report](https://img.shields.io/badge/Live_Report-dishasawantt.github.io%2Fexcel--agent-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://dishasawantt.github.io/excel-agent/)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)](https://dishasawantt.github.io/excel-agent/)
[![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![No Build](https://img.shields.io/badge/No_Build-zero_deps-4c1?style=for-the-badge)](#)

**[What's Inside](#-whats-inside) · [The 10 Tests](#-the-10-tests) · [Local Preview](#-local-preview) · [Deploy](#-deploy)**

</div>

<p align="center">
  <a href="https://dishasawantt.github.io/excel-agent/">
    <img src=".github/assets/hero.png" alt="Excel AI Agent — Test Evidence Report cover and table of contents" width="820">
  </a>
</p>

---

## Overview

This repository is a **test-evidence portfolio**: a self-contained, publication-style report that shows an Excel AI agent doing real spreadsheet work — reading structure, explaining formulas, making safe edits, and verifying results — and proves each claim with **paired before/after screenshots**.

It's a static site: no build step, no API keys, no dependencies. Typography loads from Google Fonts; everything else is local.

> **Read it live:** [dishasawantt.github.io/excel-agent](https://dishasawantt.github.io/excel-agent/)

## 📦 What's Inside

```
index.html            ← GitHub Pages entry point (14-page report)
report-screenshots/   ← 20 PNGs (tests 01–10, before + after)
.nojekyll             ← lets GitHub serve underscore-prefixed folders
```

## 🖼️ Before / After

Every test pairs the starting spreadsheet with the agent's verified result:

| Before | After |
|---|---|
| ![Before](report-screenshots/test-01/before.png) | ![After](report-screenshots/test-01/after.png) |

## 📸 Report Pages

| | |
|:--:|:--:|
| ![Introduction and methodology](.github/assets/gallery/methodology.png) | ![Test 01 evidence](.github/assets/gallery/test01.png) |
| **Introduction & test methodology** | **Test evidence — before / after** |
| ![Test 05 safe edit](.github/assets/gallery/test05.png) | ![Summary of verified changes](.github/assets/gallery/summary.png) |
| **Safe-edit test (before / after)** | **Summary of verified changes** |

## 🧪 The 10 Tests

| # | Test | Focus |
|---|---|---|
| 01 | Structure Summary | Reading sheet layout |
| 02 | Formula Explanation (H10) | Explaining a formula |
| 03 | Cross-Sheet Links | Tracing references |
| 04 | Nested IF (Status Formula) | Logic comprehension |
| 05 | Safe Edit (Tax Rate) | Guarded value change |
| 06 | DATEDIF Formula | Date arithmetic |
| 07 | Data Question (Reorder Flags) | Answering from data |
| 08 | Edit + Verify (Bonus %) | Edit then re-check |
| 09 | Error Check | Detecting mistakes |
| 10 | Export & Audit Log | Traceable output |

## 🖥️ Local Preview

Open `index.html` in any browser — keep `report-screenshots/` alongside it (images use relative paths).

```bash
git clone https://github.com/dishasawantt/excel-agent.git
cd excel-agent
python -m http.server 8080   # then open http://localhost:8080
```

## 🌍 Deploy

1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch** → **main** / **/ (root)**
3. Live at `https://dishasawantt.github.io/excel-agent/`

> **Note:** upload the whole folder, not just `index.html` — the images resolve via relative paths under `report-screenshots/`, and `.nojekyll` keeps GitHub from ignoring underscore-prefixed folders.

---

<div align="center">

### Disha Sawant
**AI Application Engineer** · M.S. Computer Engineering @ SDSU

[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dishasawantt.github.io/resume)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/disha-sawant-7877b21b6)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dishasawantt)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dishasawantt@gmail.com)

</div>
