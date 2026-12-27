---
title: About Example Press
description: Editorial principles behind Example Press and practical steps for adapting this print starter repository.
summary: "Example Press is a minimal single-source publishing starter demonstrating strict-CSP web and print publishing with jekyll-theme-modootoday."
sources:
  - {title: "jekyll-theme-modootoday repository", url: "https://github.com/modootoday/jekyll-theme-modootoday"}
  - {title: "Example Press starter repository", url: "https://github.com/modootoday/jekyll-theme-modootoday-print-starter"}
---
# About Example Press

Example Press is the official print starter for `jekyll-theme-modootoday`. It exists to prove that technical teams, educators, and independent publishers can maintain clean web documentation and press-ready PDFs from a single repository of plain Markdown files.

## Editorial principles

1. **One canonical source:** Prose, code examples, tables, and equations live once in Git. Print layouts adapt pagination and chrome without duplicating content.
2. **Strict security by default:** Static MathML, inline-free SVG diagrams, and declarative CSS rules satisfy strict Content Security Policies on both screen and PDF exports.
3. **Accessible across formats:** Every figure provides meaningful alternative text and explicit dimensions, headings follow strict hierarchy, and every page publishes a clean Markdown twin.
4. **Honest examples:** Synthetic demonstration papers are clearly labeled as fictional so readers never mistake layout fixtures for real empirical studies.

## Adapting this starter

To turn Example Press into your own handbook, curriculum, or technical report series:

1. Update `title`, `description`, `url`, and `modootoday.print` settings in `_config.yml`.
2. Replace `assets/images/og.webp` with your own `1200 × 630` social card and update `modootoday.og_image.alt`.
3. Update `.well-known/security.txt` with your issue tracker or security contact and keep `expires` current.
4. Replace the sample editions under `workbooks/` and `papers/`, updating `_data/nav/main.yml` and `_data/nav/footer.yml`.
5. Run `modootoday-stubs . --twins --pwa --write` and verify with `modootoday-check` before publishing.

## License

The starter theme and configuration are distributed under the MIT License. See the [theme repository](https://github.com/modootoday/jekyll-theme-modootoday) for full details and documentation.

## Explore further

- [Home](index.md)
- [Edition catalog](catalog.md)
- [PDF workflow guide](guides/pdf-workflow.md)
- [Colophon](colophon.md)
