---
title: Reading on paper
description: A fictional example paper (not real research) demonstrating the paper print style, counters, static MathML, and endnotes.
summary: "Fictional example paper (not real research) illustrating numbered sections, sequential figure and equation counters, pre-rendered static MathML under strict CSP, and collected endnotes."
sources:
  - {title: "W3C MathML Core Specification", url: "https://www.w3.org/TR/mathml-core/"}
  - {title: "jekyll-theme-modootoday: Static math and print extensions", url: "https://modootoday.github.io/jekyll-theme-modootoday/guides/configuration/"}
print: paper
author: Alex Kim
affiliations:
  - Example Press Research
keywords:
  - print media
  - typography
  - static web
  - strict csp
sections: [intro, method, results, refs]
---
# Reading on paper

> [!NOTE]
> This is a **fictional example paper** (not real research). Its claims, numbers, and bibliography entry exist solely to demonstrate layout, counters, static MathML, figures, and endnotes across web and print editions.

## Introduction

Single-source publishing keeps technical writing accessible in a browser while supporting predictable pagination on A4 or Letter paper[^1]. When the same Markdown source feeds both HTML pages and print PDFs, editorial corrections propagate immediately without reconciling separate word-processor exports.

### Motivation for deterministic pagination

Long-form documents require stable visual anchors: section numbers, numbered figures, equation references, and endnotes. Readers moving between a laptop screen and a printed proof rely on consistent labels across formats.

### Scope of this synthetic example

This fictional note illustrates four core mechanics of the `paper` print style:

- Sequential heading, figure, and equation counters driven by CSS rather than manual numbering.
- Pre-rendered static MathML stored under `_data/math/` so strict Content Security Policies stay intact.
- Inline-free SVG diagrams sized with explicit `width`, `height`, and descriptive `alt` text.
- Footnotes collected automatically into an endnotes block following the references section.

## Method

To satisfy strict Content Security Policies without client-side JavaScript math engines, display equations are pre-rendered into MathML and mapped by SHA-256 hash inside `_data/math/papers--reading-on-paper.yml`[^2]. Inline-free SVG figures provide resolution-independent diagrams across both screen DPIs and print presses.

### Plate preparation

Each diagram uses a warm paper background, high-contrast ink strokes, and explicit dimensions so layout shifts stay at zero during browser load and print rendering.

![Schematic comparing a browser layout view with static MathML and SVG against a matching A4 portrait print sheet with running header and footer](../../assets/images/diagram.svg)

*Figure setup: matching browser and A4 portrait geometry*

### Static display equation

The equation below renders from cached MathML with zero external scripts or network calls:

$$
E = mc^2
$$

Even inline references such as $E = mc^2$ render as static MathML under strict CSP without client-side scripts.

### Two-pass PDF build integration

When `modootoday.print.pdf: true` is enabled in `_config.yml`, the site workflow exports a tagged PDF through headless Chromium and verifies bookmark page numbers across two passes[^3].

![Pipeline diagram showing static HTML and MathML passing through Chromium Pass 1 outline extraction, Pass 2 TOC page injection via textContent, and tagged PDF mismatch verification](../../assets/images/paper-pipeline.svg)

*Two-pass PDF rendering and bookmark verification pipeline*

## Results

Observe how Figure 2 increments sequentially after Figure 1 without skipping a number for the display equation in the preceding section. Independent CSS counters ensure equations, figures, and tables never collide when chapters are reordered.

### Synthetic comparison summary

The table below records synthetic placeholder-free demonstration values for checking print alignment, cell padding, and hairline borders across portrait sheets:

| Case | Format | Inline scripts | External font calls |
|---|---|---|---|
| One | Web HTML | 0 | 0 |
| Two | A4 PDF (pass 2) | 0 | 0 |

### Observations on archival readability

Printed sheets preserve generous margins, restrained accent color, and crisp vector rules. Because every figure and equation compiles natively into HTML, MathML, and SVG, archival copies remain self-contained without proprietary plugins.

## References

1. Example, A. (2026). *Fictional notes on static publishing*. Example Press. (Synthetic demonstration citation.)

[^1]: Example footnote collected into the endnotes block after the references section.
[^2]: Static math renders directly as MathML from `_data/math/` without client-side scripts or external network requests.
[^3]: See the [PDF workflow guide](../guides/pdf-workflow.md) for the exact two-pass Chromium flags and mismatch guard behavior.
