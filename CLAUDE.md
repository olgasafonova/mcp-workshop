# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Materials for a one-hour MCP (Model Context Protocol) workshop, "From Explorer to Architect". The audience is developers, product people, designers and marketers. `README.md` has the workshop flow.

## Project Structure

- `presentation.html`: the scrollable deck. It shows each slide in an iframe and loads them from an explicit list of files in its script, so a new or renamed slide must be changed in that list too.
- `slides/`: one self-contained HTML file per slide, named `slide-NN-name.html`. A `b` suffix (`slide-08b`, `slide-11b`) puts a slide between two numbers. Also icons, logos, QR codes and the export scripts.
- `slides/export/`: exported PNGs and PDFs. They are tracked in git.
- `Brockmann-style-for-pdf-decks.md`: the design system for the slides (1920x1080 canvas, grid, type sizes, colours, export resolution). Read it before changing a slide.
- `index.html`, `guides/`, `gleif-starter-kit/`: the attendee setup page and guides for Claude Desktop and the GLEIF MCP server.
- `carousel-exports/`, `content/`, `reference/`, `diagrams/`, `screenshots/`, `assets/`: LinkedIn carousel, post drafts, background material and images.
- `scripts/go-live.sh`: makes the GitHub repository public and turns on GitHub Pages.

## Exporting the slides

There is no build step. Each slide is plain HTML with its own inline CSS and opens directly in a browser.

To export, from `slides/`:

```bash
npm install
npx playwright install chromium   # first time only
node export-slides.js
```

`export-slides.js` is the current script (last changed 05-02-2026). It finds every `slide-*.html`, sorts them by number with `b` slides after their number, screenshots each at 1920x1080 with `deviceScaleFactor: 4`, and joins the PNGs into `slides/export/MCP-Workshop-Slides.pdf` with `pdf-lib`. Output files are numbered by position (`slide-01.png` to `slide-21.png`), not by the source file's number.

The script reads and writes fixed absolute paths under `/Users/olgasafonova/Projects/MCP-workshop/slides`. It works on that checkout only, whatever folder you run it from.

`export-pdf.js`, `export-pdf.mjs` and `export-slides.mjs` are older. The first two carry a 16-slide list with file names that no longer exist, and `export-pdf.mjs` imports `puppeteer`, which is not a dependency. Do not use them.

## Conventions

- Every slide body is exactly 1920x1080px with `overflow: hidden`, the Inter font, and all CSS inline in the file. There is no shared stylesheet.
- Export at 4x. The design guide gives the reason: a crisp PDF.
- A new slide needs three things: the file in `slides/`, an entry in the list in `presentation.html`, and a fresh export.
