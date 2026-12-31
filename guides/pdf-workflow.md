---
title: Two-pass PDF workflow
description: How Example Press activates the Track A two-pass headless Chromium PDF build shipped in jekyll-theme-modootoday v2.12.0.
summary: "Step-by-step guide to enabling modootoday.print.pdf: true, running two-pass Chromium PDF builds with outline verification and strict CSP checks, and maintaining table captions and running headers."
sources:
  - {title: "jekyll-theme-modootoday: Print and PDF migration", url: "https://modootoday.github.io/jekyll-theme-modootoday/recipes/print-migration/"}
  - {title: "jekyll-theme-modootoday: Configuration reference", url: "https://modootoday.github.io/jekyll-theme-modootoday/guides/configuration/"}
---
# Two-pass PDF workflow

Setting `pdf: true` under `modootoday.print` in `_config.yml` activates the Track A two-pass headless Chromium PDF build in `.github/workflows/pages.yml` on theme versions `v1.23.0` and later (including `v2.12.0`).

![Two-pass PDF build pipeline showing static HTML input, Pass 1 outline extraction, Pass 2 textContent TOC page injection, mismatch verification, and tagged PDF output](../../assets/images/paper-pipeline.svg)

## Enable PDF builds in `_config.yml`

Configure paged print options under `modootoday:` using single-line strings for running headers or footers:

```yaml
modootoday:
  csp: strict
  print:
    size: A4
    footer: "© 2026 Example Press"
    pdf: true
```

You can also add an optional single-line `header:` string (suppressed automatically on workbook cover pages) or switch `size:` to `Letter`. Never embed newlines, control characters, or template expressions inside `header:` or `footer:`.

## How the two passes work

1. **Pass 1 (outline extraction):** Chromium loads `_site` over local HTTP with strict CSP headers, prints a tagged PDF (`outline: true`), and `outline.mjs` reads each heading's page number.
2. **Pass 2 (TOC fill):** For `[data-mt-pdf-toc]` pages, the script fills matching `.mt-toc-page` nodes with `textContent` only—no `innerHTML`, no inline scripts, and no Jekyll rebuild.
3. **Mismatch guard (`--check`):** The script compares pass-1 and pass-2 bookmark trees. If any heading shifted pages, it retries once to converge and exits `1` on unresolved drift so stale page numbers never ship.

## Running locally

After building the site with Jekyll, invoke the theme's zero-dependency PDF builder script directly:

```sh
node path/to/theme/script/pdf/build-pdf.mjs \
  --site _site \
  --page / \
  --out _site/pdf/site.pdf \
  --strict-csp \
  --check
```

Add `--toc-json dist/toc.json` to emit the extracted bookmark outline as structured JSON for downstream auditing or release notes.

## Optional features to pair with PDFs

| Option | Where set | Purpose |
|---|---|---|
| `tables:` | Page front matter | Adds non-breaking `Table N.` captions via CSS counters |
| `edition:`, `date:`, `authors:` | Workbook front matter | Renders cover metadata inside `.mt-hero` on page 1 only |
| `math: {mode: static}` | `_config.yml` | Keeps equations rendered as strict-CSP MathML from `_data/math/` |
| `fonts-noto-cjk` | Actions workflow (auto) | Installed automatically when site languages include `ko`, `ja`, `zh-CN`, or `zh-TW` |

## What stays intentionally out of scope

Track A targets clean digital booklets, handbooks, and technical papers.

Commercial prepress—bleed, crop marks, CMYK, custom `@page` margins, two-column layouts, and external engines (LaTeX, Typst, WeasyPrint)—stays outside this starter's scope.

## Related pages

- [Workbook example](../../workbooks/first-website.md) — mixed-orientation layout and landscape table captions.
- [Paper example](../../papers/reading-on-paper.md) — fictional paper with static MathML and endnotes.
- [Colophon](../../colophon.md) — typography, color palette, and strict CSP posture.
