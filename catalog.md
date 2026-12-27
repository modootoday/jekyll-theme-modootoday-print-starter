---
title: Edition catalog
description: Complete directory of Example Press workbooks, fictional papers, production guides, and machine-readable artifacts.
---
# Edition catalog

Browse every edition published by Example Press, along with supporting production documentation and machine-readable discovery endpoints.

## Printable editions

| Edition | Style | Key features |
|---|---|---|
| [Build your first website](workbooks/first-website.md) | `workbook` | Cover metadata (`edition`, `date`, `authors`), landscape table with caption, expanded FAQ, checklist, screen-only links, print-only answer key |
| [Reading on paper](papers/reading-on-paper.md) | `paper` | Fictional example paper (not real research) with affiliations, keywords, numbered figures and equations, static MathML, and endnotes |

## Guides and reference

| Page | Purpose |
|---|---|
| [PDF workflow guide](guides/pdf-workflow.md) | Configuration and CI verification for the Track A two-pass headless Chromium PDF build |
| [Colophon](colophon.md) | Paper geometry, palette, inline-free SVG plates, strict CSP, and discovery posture |
| [About Example Press](about.md) | Editorial philosophy, license notes, and starter customization checklist |

## Visual plates

| Asset | Dimensions | Used in |
|---|---|---|
| `assets/images/og.webp` | `1200 × 630` | Open Graph and social preview metadata |
| `assets/images/workbook-layout.svg` | `800 × 380` | [Build your first website](workbooks/first-website.md) |
| `assets/images/paper-pipeline.svg` | `800 × 340` | [Reading on paper](papers/reading-on-paper.md), [PDF workflow guide](guides/pdf-workflow.md) |
| `assets/images/diagram.svg` | `640 × 280` | [Reading on paper](papers/reading-on-paper.md) |

## Machine-readable endpoints

- `robots.txt` — crawler permissions, `Content-Signal` preferences, and sitemap reference.
- `sitemap.xml` — generated automatically by `jekyll-sitemap`.
- `search.json` — client-side search index powering the command palette.
- `llms.txt` and `llms-full.txt` — concise and full Markdown indexes for language models and agents.
- `.well-known/security.txt` — RFC 9116 vulnerability reporting contact and expiration timestamp.
- `.well-known/tdmrep.json` — W3C TDM Reservation Protocol declaration.
