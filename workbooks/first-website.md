---
title: Build your first website
description: A practical workbook formatted for screen reading and mixed-orientation A4 or Letter booklet printing.
summary: "Hands-on workbook demonstrating cover metadata, horizontal-rule page breaks, landscape tables with captions, expanded FAQs, checklists, screen-only navigation, and print-only answer keys."
sources:
  - {title: "jekyll-theme-modootoday: Print and PDF migration", url: "https://modootoday.github.io/jekyll-theme-modootoday/recipes/print-migration/"}
  - {title: "W3C CSS Paged Media Module Level 3", url: "https://www.w3.org/TR/css-page-3/"}
print: workbook
edition: "Second Edition"
date: 2026-12-27
authors:
  - "Example Press Editorial"
tables:
  - {index: 1, caption: "Comparison of default, workbook, and paper print styles"}
sections:
  - {c: steps, name: ch1}
  - ch2
  - {name: wide, print: {page: landscape}}
  - {c: faq, name: faq}
  - {name: check, print: {break: none}}
  - {name: more, print: false}
  - {name: answers, print: only}
---
# Build your first website

An instructional workbook designed to read continuously in a browser and print cleanly as an A4 or Letter booklet. Every chapter lives in plain Markdown so editors review prose, code, and tables in standard version control.

[Start with the plan](#1-plan)

## 1. Plan

The page you read on a screen is the page you print, so one source serves both readers without duplicate files or manual layout sync.

### Define the reader and outcome

Write a one-sentence objective before creating pages. Keep each chapter scoped to a single practical milestone that fits comfortably within two to four printed sheets.

### Map the information architecture

Group content into predictable sections: introduction, step-by-step instructions, reference tables, verification checklist, and review questions. Separate screen navigation helpers from print-only appendices using section metadata rather than conditional templates.

### Sketch the page anatomy

```text
cover (print only: title, edition, date, authors)
header
  title and navigation (screen only)
main
  chapters, figures, and numbered tables
  faq (expanded automatically in print)
  checklist (run-on with break: none)
footer (running page footer on sheets 2+)
```

<img src="../../assets/images/workbook-layout.svg" alt="Diagram showing one Markdown source file rendering both a continuous screen edition and mixed-orientation A4 or Letter printed workbook sheets" width="800" height="380">

## 2. Write

Draft plain Markdown headings, ordered lists, code fences, and tables. Avoid raw layout markup so every page remains readable on GitHub, inside Markdown twins, and across static site generators.

Standard horizontal rules stay simple section dividers on screen and on GitHub.

---

On pages declaring `print: workbook` or `print: paper`, a horizontal rule inserts a deliberate page break when printed or exported to PDF. Use this sparingly to begin major exercises, worksheets, or tear-out checklists at the top of a fresh sheet.

### Keep media strict-CSP ready

Prefer inline-free SVG diagrams stored under `assets/images/` with explicit `alt`, `width`, and `height` attributes. Vector plates scale crisply at 300 DPI and beyond without pixelation or external font fetches.

### Write descriptive alt text

Describe what a figure teaches rather than restating its filename. Screen readers and plain-text Markdown twins both rely on concise, factual descriptions.

## 3. Compare

Wide reference tables benefit from a landscape sheet so columns remain legible without shrinking body type. Declare `print: {page: landscape}` on the matching entry in `sections:` to rotate only that section while keeping neighboring chapters portrait.

| Layout | Orientation | Cover | Counters | Break rule | Details | Notes |
|---|---|---|---|---|---|---|
| default | portrait | no | no | none | summary | inline |
| workbook | mixed | yes | no | section | expanded | inline |
| paper | portrait | no | yes | manual | expanded | endnotes |

Table captions declared via front matter `tables:` keep body Markdown clean and render sequential labels (`Table 1.`, `Table 2.`) through CSS counters in both screen and print views.

## Questions

### Is the theme free for books and workshops?

Yes. `jekyll-theme-modootoday` is MIT licensed and works on both classic GitHub Pages (`remote_theme`) and Jekyll 4 builds.

### How do I switch between A4 and US Letter?

Change `modootoday.print.size` in `_config.yml` from `A4` to `Letter`. No page templates or prose files need edits.

### Does strict CSP block workbook printing?

No. Print pagination relies purely on declarative CSS Paged Media rules, and pre-rendered figures and tables require zero inline scripts.

### Why keep print-only sections non-confidential?

Sections marked `print: only` are hidden on screen via stylesheet rules, which means they remain present in the HTML source and Markdown twin. Never put private exams, passwords, or internal keys inside them.

## Checklist

- [ ] Confirm `sections:` matches the exact count of top-level `##` headings.
- [ ] Add `edition:`, `date:`, and `authors:` front matter for the workbook cover page.
- [ ] Verify every wide table has a landscape section and matching `tables:` caption.
- [ ] Preview every horizontal-rule page break in browser print preview or two-pass PDF output.
- [ ] Inspect vector diagrams for crisp contrast on light paper backgrounds.
- [ ] Confirm no confidential text resides inside `print: only` sections.

## Screen links

These navigation links appear on screen and are omitted automatically from printed sheets and PDF output.

- [Back to Example Press](../../index.md)
- [Browse the edition catalog](../../catalog.md)
- [Read the fictional example paper](../../papers/reading-on-paper.md)
- [Follow the two-pass PDF workflow](../../guides/pdf-workflow.md)

## Answers

Instructor and self-check notes for the workbook exercises:

1. **Plan:** A well-scoped chapter names one measurable outcome and keeps prose concise enough to fit cleanly on facing pages.
2. **Write:** Horizontal rules (`---`) stay visual dividers in web browsers and trigger explicit page breaks only in `workbook` and `paper` print modes.
3. **Compare:** Rotating only the wide comparison section preserves comfortable portrait reading measure for prose chapters while giving multi-column data full horizontal width.
4. **Security:** Because `print: only` is a CSS presentation rule rather than access control, treat all repository content as public when publishing a static site.
