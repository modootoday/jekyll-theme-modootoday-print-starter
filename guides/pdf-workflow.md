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

<img src="../../assets/images/paper-pipeline.svg" alt="Two-pass PDF build pipeline showing static HTML input, Pass 1 outline extraction, Pass 2 textContent TOC page injection, mismatch verification, and tagged PDF output" width="800" height="340">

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

1. **Pass 1 (outline extraction):** Headless Chromium loads the built static site over a local HTTP server with strict CSP headers enabled, emulates `media: "print"`, and prints a tagged PDF with `outline: true`. `outline.mjs` parses the resulting bookmark tree and extracts each heading's page number.
2. **Pass 2 (table of contents fill):** When a page contains `[data-mt-pdf-toc]`, the script writes page numbers into matching `[data-mt-toc-target="<id>"] .mt-toc-page` elements using `textContent` only—zero `innerHTML`, zero inline scripts, and zero Jekyll rebuilds.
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

The Track A workflow targets clean digital booklets, handbooks, and technical papers. Commercial prepress concerns—bleed, crop marks, CMYK separations, custom `@page` margins, two-column academic typesetting, and external engines such as LaTeX, Typst, or WeasyPrint—remain intentionally outside this starter's scope.

## Related pages

- [Workbook example](../../workbooks/first-website.md) — mixed-orientation layout and landscape table captions.
- [Paper example](../../papers/reading-on-paper.md) — fictional paper with static MathML and endnotes.
- [Colophon](../../colophon.md) — typography, color palette, and strict CSP posture.
