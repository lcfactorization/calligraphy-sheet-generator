# Calligraphy Sheet Generator — Vite + PWA + SVG Vector + Learning Loop + Dual-track PDF

> **A Type, A Trace** — Generate printable calligraphy practice sheets with Pinyin, word associations, and stroke decomposition. Supports vector PDF output.
> TRAE AI Creativity Contest entry | Evolved from "calligraphy tool" to "Chinese character learning platform"
> Live demo: https://calligraphy-sheet-generator.pages.dev/

**English** | [中文](./README.md)

---

## 🙏 AI Collaboration Acknowledgement (v3.1.1)

This release was driven by **500M tokens gifted by ZCode on Programmer's Day 2026-10-24**: **GLM-5.3** (supervision & acceptance) + **GLM-5.3-Flash** (parallel multi-agent execution); **Qwen3.8Max (web)** reviewed the implementation plan with a demo; earlier iterations used **Workbuddy**. Thanks to ZCode, Zhipu and Workbuddy.

Inspiration: the block-table layout follows the classic composition of common hard-pen calligraphy workbooks (info row / stroke progression / word panel) and [Issue #1](https://github.com/lcfactorization/calligraphy-sheet-generator/issues/1) by @icksky.

## Overview

**Calligraphy Sheet Generator** is a Vite-engineered PWA single-page application. Enter Chinese characters and automatically generate traceable practice sheets with Pinyin annotations, word associations, and stroke decomposition. Supports vector PDF export via three tracks: browser native print, jsPDF/svg2pdf, and Puppeteer.

This project is an entry in the [TRAE AI Creativity Contest](https://forum.trae.cn/t/topic/71664) (Learning & Productivity track), developed entirely with **Trae CN IDE** AI-assisted multi-agent coding.

## Key Features

| Feature | Description | Since |
|---------|-------------|-------|
| Smart Practice Sheets | Generate SVG vector grid sheets with Pinyin (tone marks included) | v1.0 |
| Word Associations | Built-in dictionary + cnchar fallback | v1.0 |
| Stroke Decomposition | SVG stroke breakdown powered by Hanzi Writer | v1.0 |
| Vector PDF Export | Three tracks: browser print + jsPDF/svg2pdf + Puppeteer | v1.0/v2.4 |
| 5 Open-Source Fonts | 4 Chinese fonts (LXGW WenKai/Light, Source Han Serif, TW-Kai) + 1 Pinyin font | v2.0 |
| 5 Grid Types | Tian / Mizi / Jiugong / Hui / Pinyin-Tian | v2.4/v2.5.3 |
| 4 Color Presets | Traditional Green / Cinnabar Red / Indigo Blue / Ink Black | v2.5.3 |
| Dark Mode | CSS variables, auto inverted color for SVG chars in dark mode | v1.0/v2.9.7 |
| PWA Offline | Installable, Service Worker cache, fully offline | v2.0 |
| Vite Engineering | ES Module + Tailwind CSS v4 + single-file build | v2.0 |
| Learning Loop | History / Settings Center / Difficulty / Templates / Vocabulary / Report | v2.1 |
| File Import | txt/md/csv/xlsx/docx | v2.2 |
| Smart Recommender | Offline rule-based, by difficulty/topic/scenario | v2.2 |
| Mobile Onboarding | 9-step first-use guide + scroll hints | v2.9.5/v2.9.7 |
| Desktop FAB Drag | Pointer Events + 8px grid snap + localStorage | v2.9.5 |
| Mobile Print Fix | Hidden iframe static document architecture | v2.9.0 |
| MatePad Adapted | HarmonyOS print PDF multi-round fixes | v2.8 |
| Stroke Order Demo | Click char grid to popup stroke-by-stroke animation, 9574 offline chars + HanziWriter dual-layer + play/pause + speed | v2.9.8 |
| Multi-Engine AI Auto-Select | **18-provider** registry (DeepSeek/Volcano Ark/Zhipu GLM/Kimi/SiliconFlow/DashScope/OpenRouter/MiniMax/StepFun/Qianfan/Hunyuan/Agnes AI/ModelScope/SenseNova/AMD Radeon Cloud + Gemini/Groq flagged unverified; APINEX measured CORS-blocked, kept for shape recognition only); two-stage key health probe + `sk-` disambiguation + deterministic best-key selection, "Auto (recommended)" by default | v3.0.4 → v3.0.6 |
| Touch/Tablet Stroke Popup | Popups auto-arrange into a grid and auto-scale (single popup can grow on tablets; desktop layout unchanged); oldest popups collapse into pills on small phones; larger touch targets, bounded drag, double-tap title bar to re-centre | v3.0.4 |
| ⚙ AI Console (Model Settings) | Unified panel for engines / models / keys: add **custom providers** (your own Base URL + OpenAI/Anthropic protocol + request-param overrides), bulk import (json/csv/txt), and **connectivity check-up** (two-stage probe + error taxonomy: auth failure / quota / model-not-found / rate-limited / unreachable) | v3.0.6 |
| 4 Key Storage Modes (off-disk by default) | Don't save (memory only, gone on reload) / remember for this tab (`sessionStorage`) / save in plain text on this device / remember long-term (PBKDF2-SHA256 **200 000** iterations + AES-GCM-256 passphrase encryption). Legacy plain-text keys are migrated into memory once on first load and **deleted from local storage** | v3.0.6 |
| Stroke Popup Centred on the *Visual* Viewport | Sized against `visualViewport` (not the layout viewport / `100vh`) via `--sd-avail-w/h`; a single popup sits at the **exact centre of the visible area** — including with the soft keyboard up, under pinch-zoom + pan, and while the mobile address bar shows/hides; 2–4 popups lay out as a grid with the **orphan last row centred** | v3.0.6 |
| Incremental Repaint (font / grid colour / grid style) | Each cell SVG is split into a grid layer + a content layer. Switching font only rewrites the `font-family` attribute; switching colour only repaints lines; switching style only repaints the grid. Pinyin, word-association and stroke-decomposition nodes **stay in place** — `pinyin()` / `getZuCi()` / `loadStrokes()` are never re-invoked. Verified in a real browser (`npm run verify:refresh`): after a font switch all **338 probes survive** and the stroke queue stays at `pending=0`; the negative control (changing the input text) wipes them to **0/338** with `pending=2`, proving the assertions are not vacuously true | v3.0.7 |
| Auto-Reflow After Importing Characters | "Import File" renamed to "Import Characters"; fixed a dispatch-order bug — the re-render event used to fire *before* the textarea was filled (so enhanced-format imports reflowed the sheet from the **old** text), and the plain-text path fired nothing at all | v3.0.7 |
| Full-Volume Textbook Character Presets | Three new groups, **one per semester**: "Grade 5 Vol.1" (217 chars), "Grade 5 Vol.2" (180), "Grade 6 Vol.1" (180) — taken from the PEP unified-edition textbook's per-lesson character-writing tables, kept in textbook order. Grade 6 Vol.2 can be added by copying one entry once the data is available | v3.0.7 |
| Block-Table Copybook Layout (per-character card) | A second layout coexisting with the classic sheet, **one card per character**: info row (one-cell-wide short pinyin 4-line grid + stroke count + stroke-order breakdown SVG) + main table (model char + tracing cells + blank free-writing cells) + word panel (one word per row, 2–4 characters, three visibility tiers); AI multi-word generation, manual rewrite, stroke-order popup on click; shares grid type / colour preset / font settings with the classic layout via incremental repaint; `layoutType` switchable from three places (toolbar / sidebar / settings), classic stays untouched by default and the block-table engine falls back to the classic renderer on dynamic-import failure; A4 printing keeps every block intact across pages; new gate `npm run verify:blocktable` (50 assertions); AI word generation allows common 4-character idioms | 🆕 New Feature (v3.1.0) |
| Pagination Integrity & Pinyin Aspect-Ratio Fix | Explicit `.bt-page` pagination (`page-break-after`, **no longer relying on browser fragmentation**): a **fixed 6 characters per page** (compressed header, engine-verified 261.98mm ≤ 275mm budget), the last page padded with **empty grid cells** (complete grid, blank content — keep practising), sheet title on the **first page only**, multi-page paper-card preview on screen; the stroke-order strip adapts to multi-stroke characters (proportional shrink down to 2.5mm, a "+N" badge for the truncated tail, click to open the animated stroke-order demo), and the pinyin 4-line grid separates rules from text so characters scale **proportionally without distortion**, the grid hugs the **left edge** at exactly **one cell wide**, and the edge verticals are hidden; zero impact on the classic layout | 🆕 New Feature (v3.1.1) |

## Quick Start

### Method 1: Online (Recommended)

Visit https://calligraphy-sheet-generator.pages.dev/
- PWA installable to desktop/mobile home screen
- Works offline after first load
- 16-step onboarding on first visit (v2.9.8)

### Method 2: Local Development

```bash
npm install
npm run dev          # http://localhost:3000
```

### Method 3: Build & Preview

```bash
npm run build        # build to dist/
npm run preview      # preview at http://localhost:4173
```

### Method 4: Puppeteer Vector PDF (Desktop)

1. Install [Node.js](https://nodejs.org/) v18+
2. Run `npm install` in the project directory
3. Double-click `启动Puppeteer.bat` (Windows) or `./启动Puppeteer.sh` (macOS/Linux)
4. Browser opens automatically, click the purple Puppeteer button for one-click vector PDF

## Project Structure

```
calligraphy-sheet-generator/
├── index.html               # Vite entry HTML (dual-column layout + FABs + input panel)
├── vite.config.js           # Vite config (PWA + SingleFile + Tailwind, cssMinify:false)
├── package.json             # Dependencies (v3.0.7, ES Module)
├── puppeteer-pdf.cjs        # Puppeteer vector PDF CLI script (CommonJS)
├── puppeteer-server.cjs     # Puppeteer HTTP server (/health + /api/generate-pdf + static dist)
├── matepad-simulate.cjs     # MatePad print simulation test script
├── 启动Puppeteer.bat/.ps1/.sh # Cross-platform launch scripts (3-step check)
├── 字帖生成器.html          # Legacy standalone HTML (contest initial version, kept for history)
├── README.md / README_EN.md # Chinese/English main docs
├── README_contest.md        # Original contest doc + iteration appendix
├── CHANGELOG.md             # Version history (v1.0 → v3.0.7)
├── TASK_BOARD.md            # v2.4.0 refactor task board + evolution
├── .github/workflows/       # GitHub Actions auto-deploy to GitHub Pages (trigger: main / retake)
├── functions/
│   └── _middleware.js       # Cloudflare Pages analytics middleware (IP/device/browser tracking + /api/report /api/stats /api/health)
├── analytics/
│   ├── README.md            # Analytics setup guide (detailed steps)
│   ├── setup.ps1            # One-click setup script (D1 + Functions + Cron Worker)
│   └── cron-worker/         # Daily email report worker (08:00 Beijing time)
├── scripts/
│   ├── verify-fonts.sh      # Validates the bundled woff2 fonts (CI + local)
│   └── download-fonts.sh    # Compat shim (forwards to verify-fonts.sh for legacy build configs)
├── public/
│   ├── icon-*.svg           # PWA icons (192/512/maskable)
│   └── fonts/               # 4 woff2 fonts bundled in the repo (~48 MB)
├── fonts/
│   └── texgyreadventor-regular.otf  # Pinyin font (GUST, local fallback)
└── src/
    ├── main.js              # Entry: CSS imports + module imports + event binding
    ├── contracts/           # Interface contracts (GridCellProps/GridType/RenderMode)
    ├── components/          # GridEngine.js (SVG engine) + Sidebar.js
    ├── utils/               # pdfExport.js (dual-track PDF)
    ├── data/                # customZuCi / templates / vocabulary
    ├── modules/             # 15 JS modules (fontManager/pinyin/zuci/strokes/settings/...)
    └── styles/              # 18 CSS modules
```

> **Font Policy**: The repo ships TeX Gyre Adventor (GUST Font License) in `fonts/` and four Chinese woff2 fonts in `public/fonts/` (~48 MB, committed). CI performs **no font download or conversion** — `scripts/verify-fonts.sh` only validates that the bundled files are present and well-formed. All 4 Chinese fonts are open-source (SIL OFL 1.1 / ARPH). Commercial fonts were removed for license compliance.
>
> ⚠ **`TW-Kai.woff2` has no surviving public upstream** — the original `anthonyfok/TW-Kai` repository was deleted and its release URL now returns 404. The copy in this repository is the only one; do not delete it (`git checkout -- public/fonts/` restores it).
>
> Note: v3.0.4–v3.0.5 downloaded and converted fonts at CI time via `scripts/download-fonts.sh`. That approach is retired: `pip3 install fonttools` fails under PEP 668 on GitHub's Ubuntu 24.04 runners, and the TW-Kai URL 404s — together these aborted the build under `set -e`, so no deployment after 2026-08-15 actually shipped.

## Built with Trae CN IDE

This project was developed through human-AI co-creation in **Trae CN IDE** with multi-agent parallel collaboration:

| Key Task | Description |
|----------|-------------|
| v2.4.0 SVG refactor | Multi-agent: Master + A(SVG engine) + B(PDF) + C(UI) + D(build/docs) |
| v2.8.x MatePad fixes | Multi-round mobile print PDF debugging |
| v2.9.0 iframe architecture | Root-fix mobile print header/footer |
| v2.9.5 swarm | 3 groups: cross-platform scripts / mobile onboarding / desktop FAB drag |
| v2.9.7 onboarding enhancement | 9-step guide + dark mode inverted color |
| v2.9.8 stroke order demo | Stroke-by-stroke animation popup + 16-step onboarding + dark/touch/mobile bug fixes |

Trae AI played a decisive role in: SVG vectorization, multi-agent coordination, cross-platform encoding, mobile print architecture, and the dual-track PDF strategy.

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Build | Vite 5 + vite-plugin-pwa + vite-plugin-singlefile | ES Module |
| CSS | Tailwind CSS v4 + 18 custom CSS modules | cssMinify disabled to protect print rules |
| Pinyin | [pinyin-pro](https://github.com/zh-lx/pinyin-pro) (MIT) | Automatic tone marks |
| Dictionary | [cnchar](https://github.com/theajack/cnchar) (MIT) | Word lookup |
| Strokes | [Hanzi Writer](https://github.com/chanind/hanzi-writer) (MIT) | SVG decomposition |
| PDF | `window.print()` + jsPDF/svg2pdf + Puppeteer | Triple-track |
| Fonts | FontFace API + base64 pinyin font | 5 open-source fonts |
| Themes | CSS variables + `data-theme` | Light/Dark with auto inverted color |
| AI IDE | **Trae CN IDE** | Full development lifecycle, multi-agent |

## License

- **Source code**: MIT + NO CLAUDE License (MITNC-1.0) — MIT-style terms for everyone except Anthropic, PBC and its affiliates; see [LICENSE](./LICENSE)
- **Built-in font**: `texgyreadventor-regular.otf` — GUST Font License, freely distributable
- **CI-downloaded fonts**: 4 Chinese fonts under SIL OFL 1.1 / ARPH
- **Privacy**: Fully offline. No data uploaded anywhere.

## Contributing

Issues and Pull Requests are welcome!

---

*A character, a world. A stroke, a universe. May this small tool contribute to the teaching and preservation of Chinese calligraphy.*

*Contest link: https://forum.trae.cn/t/topic/71664*
