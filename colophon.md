---
title: Colophon
description: Technical colophon covering typography, paper proportions, vector graphics, strict CSP, accessibility, and Markdown twins on Example Press.
summary: "Production notes documenting how Example Press builds accessible HTML, static MathML, inline-free SVG plates, strict-CSP headers, PWA support, and verified two-pass PDFs."
sources:
  - {title: "RFC 9116: security.txt", url: "https://www.rfc-editor.org/rfc/rfc9116"}
  - {title: "W3C TDM Reservation Protocol", url: "https://www.w3.org/2022/tdmrep/"}
---
# Colophon

This site is generated from plain Markdown files using `jekyll-theme-modootoday` `v2.12.0` on GitHub Pages (`remote_theme`). No custom Jekyll plugins, inline JavaScript, or external font CDNs are required at build or reading time.

## Format and pagination

- **Default trim size:** ISO A4 (`210 × 297 mm`), configurable to US Letter (`8.5 × 11 in`) via `modootoday.print.size`.
- **Mixed orientation:** Individual sections opt into `print: {page: landscape}` for wide comparison tables while keeping adjacent prose portrait.
- **Running furniture:** Single-line running footer (`© 2026 Example Press`) suppressed on workbook cover pages.
- **Digital delivery:** Tagged PDF generated automatically in CI via headless Chromium two-pass verification (`modootoday.print.pdf: true`).

## Graphics and mathematics

- **Social preview card:** `assets/images/og.webp` (`1200 × 630` WebP) rendered on a warm archival paper ground (`#F6F2EA`) with oxblood editorial accent (`#9F1239`) and deep ink typography (`#1C1917`).
- **Diagrams:** Inline-free SVG plates stored under `assets/images/` with explicit `width`, `height`, `viewBox`, `<title>`, `<desc>`, and descriptive `alt` text.
- **Equations:** Pre-rendered MathML stored under `_data/math/` and matched by SHA-256 hash so strict CSP blocks nothing.

## Security, privacy, and discovery

- **Content Security Policy:** `modootoday.csp: strict` across HTML and PDF verification passes.
- **Structured data:** `modootoday.schema.strict: true` validates generated JSON-LD graphs.
- **Offline readiness:** Progressive Web App manifest and service worker enabled (`pwa: {enabled: true, short_name: "Example Press"}`).
- **Search:** Built-in keyboard command palette backed by `search.json`.
- **Discovery files:** `llms.txt`, `llms-full.txt`, `robots.txt` (with `Content-Signal` and `Sitemap`), `sitemap.xml` via `jekyll-sitemap`, `.well-known/security.txt`, and `.well-known/tdmrep.json`.
- **Markdown twins:** Every content page ships a byte-faithful Markdown twin stub for agents and archival indexing.

## Navigation

- [Home](index.md)
- [Edition catalog](catalog.md)
- [About Example Press](about.md)
