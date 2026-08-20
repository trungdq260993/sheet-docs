<div align="center">

<img src="assets/logo.svg" alt="SheetDocs" width="88" height="88">

# SheetDocs

**One spreadsheet → one Word file per row.**

A single-file web app that runs entirely in your browser. It reads a spreadsheet, fills a Word
template by column name, and writes one `.docx` per row, downloaded as a `.zip`.

[![License: MIT](https://img.shields.io/badge/License-MIT-2436C6.svg)](LICENSE)
[![No build step](https://img.shields.io/badge/build-none-177C43.svg)](#deployment)
[![Offline](https://img.shields.io/badge/offline-100%25-177C43.svg)](#privacy)
[![No CDN](https://img.shields.io/badge/CDN-none-E8431F.svg)](#privacy)

[Tiếng Việt](README.md) · **English**

</div>

---

Nothing is uploaded to any server. Every library — the typeface included — is embedded in the
file, so double-clicking it works: no network, no install.

## Table of contents

- [Quick start](#quick-start)
- [Features](#features)
- [How it works](#how-it-works)
- [Template syntax](#template-syntax)
- [Naming the output files](#naming-the-output-files)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Vietnamese / English](#vietnamese--english)
- [Edit a file, then reload it](#edit-a-file-then-reload-it)
- [Privacy](#privacy)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Under the hood](#under-the-hood)
- [Current limitations](#current-limitations)
- [Troubleshooting](#troubleshooting)
- [Browser support](#browser-support)
- [Contributing](#contributing)
- [License](#license)

## Quick start

```bash
git clone https://github.com/trungdq260993/sheet-docs.git
cd sheet-docs
open app.html          # macOS · use xdg-open on Linux, start on Windows
```

Or skip the clone entirely: download `app.html` on its own and double-click it — that one
file is the whole app.

Try it with the sample data in the repo:

1. Drag `sample_data.en.xlsx` onto box **1**.
2. Drag `sample_template.en.docx` onto box **2**.
3. Check the preview and adjust the naming rule if you like.
4. Hit **Generate … & download .zip**.

The samples come as a matched pair per language — `*.en.*` for English
(`StudentID`, `FullName`, …) and the unsuffixed files for Vietnamese
(`MaSo`, `HoTen`, …). Same document, same layout, only the wording differs.

> [!TIP]
> `index.html` is a bilingual landing page with the full walkthrough — open it in a browser.

## Features

- **Bulk merge** — every spreadsheet row becomes its own Word file, delivered in one `.zip`.
- **Layout preserved** — fonts, sizes, tables, headers and footers survive untouched.
- **Live preview** — see the filled text for any row before exporting, substitutions highlighted.
- **Match checking** — an `x/y matched` meter and coloured chips show which placeholders have no column.
- **Pattern-based file names** — `{ColumnName}` tokens, illegal characters stripped, duplicates handled.
- **Multi-sheet files** — pick the sheet in the UI; switching recalculates instantly.
- **Jump to any row** — type the row number into the box between the ‹ › buttons instead of clicking through.
- **Drop files anywhere** — drop on any part of the page and the app routes each file to the right
  box by extension; both files at once works too.
- **Blank rows skipped** — empty rows, or rows holding only spaces, never become empty `.docx` files.
- **Naming rule remembered** — it survives to your next visit, as long as it still matches a column
  of the new spreadsheet.
- **Cancel mid-run** — change your mind during a long export and hit **Cancel**; leaving the page
  while it runs asks for confirmation.
- **Reload in place** — edit the file in Office, hit **Reload**, no need to pick it again.
- **Bilingual VI / EN** — switch language mid-task without losing state.
- **Single-row export** — sanity-check one file before running the whole list.
- **Genuinely offline** — no backend, no CDN, no telemetry.

## How it works

```mermaid
flowchart LR
    A["📊 Spreadsheet<br/>.xlsx · .xls · .csv"] --> C
    B["📄 Word template<br/>.docx with placeholders"] --> C
    C{{"SheetDocs<br/>runs in your browser"}} --> D["📁 file_1.docx<br/>file_2.docx<br/>file_N.docx"]
    D --> E["🗜️ results.zip"]
```

The first row of the spreadsheet holds the column headers. Each column name becomes a
variable; anywhere you write `{ColumnName}` in the Word file, the current row's cell value
takes its place.

## Template syntax

**Spreadsheet** — the first row holds the headers:

| StaffID | FullName  | Dept        | IssuedOn   |
| ------- | --------- | ----------- | ---------- |
| 001     | Jane Doe  | Engineering | 14/08/2026 |
| 002     | John Pham | Accounting  | 14/08/2026 |

**Word** — write placeholders where values go:

```text
Dear {FullName},
Department: {Dept} — ID {StaffID}.
Issued on {IssuedOn}.
```

**Result** — `001_Jane Doe.docx`:

```text
Dear Jane Doe,
Department: Engineering — ID 001.
Issued on 14/08/2026.
```

### Rules

| Rule | Detail |
| --- | --- |
| Case-sensitive | `{FullName}` ≠ `{fullname}`. Safest route: copy the header out of Excel into Word. |
| Avoid spaces | Prefer `FullName` over `Full Name`; the app warns when headers contain spaces. |
| Missing column → blank | A placeholder with no column produces empty space, never `undefined`. |
| Reuse freely | The same column name may appear anywhere and as often as you like. |
| Whole document scanned | Placeholders in tables, headers, footers and text boxes are all picked up. |
| Values as Excel shows them | Want `14/08/2026`? Format that column in Excel and you're done. |

## Naming the output files

The **File naming rule** field takes `{ColumnName}` tokens; text outside the braces is kept verbatim.

| Token | Produces | Example |
| --- | --- | --- |
| `{ColumnName}` | That row's cell value | `{FullName}` → `Jane Doe` |
| `{NO}` | Row number, starting at 1 | `{NO}` → `1`, `2`, `3`… |
| `{STT}` `{INDEX}` `{ROW}` | Aliases of `{NO}` | `file_{STT}` → `file_1` |

Example: `DEC-{StaffID}-2026` → `DEC-001-2026.docx`

- Characters illegal in file names — `\ / : * ? " < > |` — are stripped automatically.
- Duplicate names get a `_2`, `_3`… suffix.
- If the rule resolves to an empty string, the file falls back to `file_1.docx`.
- After the spreadsheet loads, the app detects ID-like and name-like columns and pre-fills a rule.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>←</kbd> <kbd>→</kbd> | Step through previewed rows |
| <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Generate everything & download the `.zip` |

For long lists, type the row number straight into the box between the ‹ › buttons and press <kbd>Enter</kbd>.

## Vietnamese / English

The **VI / EN** switch in the header translates every string on the page, including the ones
generated by JavaScript: row/column counts, the match meter, button labels, every error message.

- On first visit the app follows your browser setting (`vi*` → Vietnamese, anything else →
  English), then remembers your choice in `localStorage`.
- Switching language mid-task **keeps your state**: loaded files, selected sheet, current row
  and naming rule all stay as they were.
- The row-number token accepts `{STT}`, `{NO}`, `{INDEX}` and `{ROW}`, so a naming rule written
  in either language keeps working when you switch back and forth.

## Edit a file, then reload it

Once a file is loaded, its box gets a **Reload** button: edit the spreadsheet or the Word file
in Office, save, hit Reload and the new version is read immediately — no need to pick the file
again. The selected sheet and the previewed row are preserved.

> [!NOTE]
> Reload is only guaranteed to see the new version in browsers that support the File System
> Access API (Chrome, Edge). Elsewhere, if the file has been overwritten, you get a message
> asking you to pick it again.

## Privacy

The spreadsheet, the template and the results all live in browser memory. There is no backend
and no network call at runtime — even the typeface is embedded as base64, so the page never
contacts Google Fonts and never exposes a visitor's IP.

The only things that survive between visits are two small values in `localStorage`: the
selected language (`sheetdocs.lang`) and the most recent file naming rule (`sheetdocs.pattern`).
No spreadsheet or template content is ever stored — closing the tab clears it from memory.

Want proof? Go offline and open `app.html`; everything still works.

## Deployment

Static files only: no build step, no backend. Upload the folder and you're done — `index.html`
at the root becomes the home page, the app lives at `/app`.

`app.html` is self-contained, so a lone copy of it still runs. `index.html` needs the `assets/`
folder (illustration) and the `sample_*` files (sample-data download links) alongside it.

| Path | Content |
| --- | --- |
| `/` | Landing page and walkthrough |
| `/app` | The Excel → Word merge app |

**Cloudflare Pages** — connect the repo under **Workers & Pages → Create → Pages**, leave
*Build command* empty and set *Build output directory* to `/`. Every push to `main`
redeploys automatically.

**GitHub Pages** — go to **Settings → Pages**, pick the `main` branch and the `/ (root)`
folder. The site will be served at `https://<your-account>.github.io/sheet-docs/`.

**Anywhere else** — Netlify, Vercel, S3 or any web server: copy the folder across.

**No hosting at all** — `app.html` alone is enough: download it and double-click. Copied on its
own, only the *About & guide* link in its footer breaks; no functionality is lost. Drop it on a
shared drive and the whole team can open it.

## Project structure

```
sheet-docs/
├── index.html                  # Home — landing page and walkthrough, bilingual
├── app.html                    # The app — one file, all libraries and fonts embedded
├── sample_data.xlsx            # Sample data — Vietnamese column names
├── sample_template.docx        # Sample template — Vietnamese
├── sample_data.en.xlsx         # Sample data — English column names
├── sample_template.en.docx     # Sample template — English
├── assets/logo.svg
├── assets/guide-vi.webp        # Numbered app screenshot used on the landing page (Vietnamese)
├── assets/guide-en.webp        # Numbered app screenshot used on the landing page (English)
├── licenses/                   # Verbatim third-party license texts
├── LICENSE                     # MIT
└── THIRD-PARTY-NOTICES.md      # Attribution for bundled libraries and fonts
```

## Under the hood

| Library | Role | License |
| --- | --- | --- |
| [SheetJS](https://github.com/SheetJS/sheetjs) | Reads `.xlsx` / `.xls` / `.csv` | Apache-2.0 |
| [docxtemplater](https://github.com/open-xml-templating/docxtemplater) | Fills values into the Word file | MIT |
| [PizZip](https://github.com/open-xml-templating/pizzip) | Opens and rewrites the `.docx` structure | MIT |
| [JSZip](https://github.com/Stuk/jszip) | Packs the results into a `.zip` | MIT |
| [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | Display typeface (embedded base64) | OFL-1.1 |

All inlined into `app.html`. No `npm install`, no bundler, no lockfile.

## Current limitations

- Plain text substitution only — no repeating tables from a list and no dynamic images yet
  (docxtemplater supports both; it would need an extension).
- Output is `.docx`; there is no direct `.pdf` export.
- Templates must be `.docx`; older `.doc` files need a Save As first.
- Everything runs on your machine's memory: a few hundred rows is comfortable, thousands get
  memory-hungry — split those into batches. If zipping runs out of memory the app reports it and
  re-enables the buttons instead of hanging. (The outer zip uses `STORE`, since each `.docx`
  inside is already compressed.)

## Troubleshooting

| Symptom | Usual cause |
| --- | --- |
| Red chips, step number turns into **!** | A placeholder doesn't match a column: letter case, stray spaces, or the wrong sheet selected. |
| "No placeholders found" | The template has no `{ }` tags, or the file is a `.doc` rather than a `.docx`. |
| "Template syntax error" | A `{ }` tag missing one brace, or nested like `{a{b}}`. |
| Dates / numbers formatted wrong | Reformat that column in Excel and hit **Reload**; values are taken as Excel displays them. |
| **Reload** doesn't see the new version | The browser lacks File System Access API support — use **Change file** instead. |
| Fewer files than rows in the spreadsheet | Empty rows, and rows holding only spaces, are skipped — the app reports how many right under box 1. |
| Accented text from a CSV comes out garbled | The CSV isn't UTF-8. The app decodes UTF-8 (BOM or not); for other encodings, open it in Excel and Save As `.xlsx`. |
| Zipping fails part-way through | The list is too large for the memory available — split it into smaller batches and export again. |

## Browser support

| Browser | Merge & export | Reload button |
| --- | :---: | :---: |
| Chrome / Edge | ✅ | ✅ |
| Firefox | ✅ | ⚠️ asks you to re-pick |
| Safari | ✅ | ⚠️ asks you to re-pick |

Below 1080px the layout collapses into a single column, so tablets and phones work fine.

## Contributing

Issues and pull requests are welcome. The project is deliberately a single file, so please note:

- Don't introduce a build step or a runtime-fetched dependency — `app.html` must stay
  **self-contained**: opened straight over `file://` with no network, it still works fully.
- `index.html` is not self-contained: it uses the images in `assets/` and links to the
  `sample_*` files. The rest of the rule still holds — no outside network calls, no CDN.
- After changing the app's UI, re-shoot `assets/guide-vi.webp` and `guide-en.webp` to match:
  load the sample pair, hide the app's header bar, pin badges 1–4 on the four boxes, export
  WebP at 2144px wide (exactly twice the 1072px display box) and keep both language versions
  the same size.
- Any user-facing string has to be added to **both** languages in the `I18N` dictionary.
- New libraries need their attribution added to `THIRD-PARTY-NOTICES.md`.

## License

SheetDocs is released under the [MIT License](LICENSE) — © 2026 Đặng Quang Trung.
The screenshots in `assets/` and the `sample_*` files are produced by this project and fall
under the same license.

The libraries and fonts bundled into `app.html` keep their own licenses; the required
attributions live in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Ship that file and the
`licenses/` folder alongside any copy of `app.html` you distribute.
