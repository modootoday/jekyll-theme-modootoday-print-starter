---
title: Example Press
description: Single-source Markdown editions that read cleanly on the web, print on A4 or Letter, and verify two-pass Chromium PDFs under strict CSP.
summary: "Example Press demonstrates jekyll-theme-modootoday print editions: a mixed-orientation workbook, a fictional numbered paper with static MathML, and a verified two-pass PDF workflow."
---
# Example Press

Documents authored once in plain Markdown, published cleanly on the web, and paginated for A4 or Letter printing without external PDF engines, inline scripts, or runtime math bundles.

![Example Press diagram showing A4 portrait and landscape sheets with two-pass PDF verification](assets/images/hero.svg#light)

## Featured editions

- [Build your first website](workbooks/first-website.md) — a practical workbook demonstrating cover metadata (`edition`, `date`, `authors`), manual section breaks, a landscape comparison table with numbered caption, expanded FAQ print answers, a run-on checklist, screen-only links, and a print-only answer key.
- [Reading on paper](papers/reading-on-paper.md) — a fictional example paper (not real research) demonstrating author metadata, affiliations, keywords, sequential section/figure/equation numbering, pre-rendered static MathML, endnotes, and editorial vector plates.

## Production guides and press notes

- [PDF workflow guide](guides/pdf-workflow.md) — how `modootoday.print.pdf: true` activates the Track A two-pass headless Chromium PDF build, outline bookmark verification, strict CSP checks, and conditional CJK font installation.
- [Edition catalog](catalog.md) — full index of every web edition, printable document, reference guide, and machine-readable discovery artifact.
- [Colophon](colophon.md) — page geometry, typography, static SVG figures, strict CSP posture, accessibility standards, and Markdown twin generation.
- [About Example Press](about.md) — editorial principles behind single-source publishing and how to adapt this starter repository for your own press or handbook.

## Key capabilities

| Capability | Configuration | Effect |
|---|---|---|
| Paged print | `modootoday.print: {size: A4, footer: "...", pdf: true}` | Enables A4/Letter pagination, cover metadata, running footer, and two-pass PDF builds |
| Strict CSP | `modootoday.csp: strict` | Zero inline scripts and pre-rendered static MathML under `_data/math/` |
| Offline & search | `search: {palette: true}`, `pwa: {enabled: true}` | Keyboard command palette search and installable offline web app manifest |
| Machine discovery | `llms.txt`, `robots.txt`, `.well-known/` | Markdown twins for every page, `Content-Signal` headers, `security.txt`, and `tdmrep.json` |
