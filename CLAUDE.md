# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static personal portfolio site (UI/UX · Web · Graphic design work) for Yuhan, built as plain HTML/CSS/JS — no build step, no package manager, no framework.

## Commands

- **Local preview**: `npx serve .` then open `index.html` (any static file server works).
- No lint/test/build commands exist in this repo.

## Architecture

- **Styling**: `css/figma-index.css` is the single global stylesheet loaded by every page ("Figma Make" design system: Hanken Grotesk font, white/light-gray background, gray-blue accents). Before styling anything, consult the `design-system` skill instead of reading `guideline/designsystem.html` directly — that file is a 960KB minified bundle not meant to be read as source.
- **Scripts**: `js/main.js` handles navigation, filtering, and animation site-wide. `js/back-to-top.js` and `js/hero-animations.js` are small standalone additions. The rest of `js/` (`bootstrap.min.js`, `jquery*.js`, `modernizr*`, `respond.min.js`) are vendored third-party libraries — don't edit them.
- **Pages**:
  - `index.html` — Web Design work listing
  - `works.html` — full works overview with chip-based category filtering + lightbox
  - `about.html` — resume / services
  - `detailpages/*.html` (68 files) — one detail page per case study, named by category + number: `graphic_detailN.html`, `ui_detailNN.html`, `web_detailN.html`. Newer pages follow a `fi-*` class-prefixed system built on a shared "sticky-hero-cover" pattern (see `design-system` and prior session notes on this pattern's stacking-context gotcha before adding a new one).
- Each detail page's images live under `detailpages/images/{graphic,ui,web}/`, numbered to match the page (e.g. `graphic17-2.jpg` → `graphic_detail17.html`).

## Working conventions (user preferences)

- **Line endings are LF, no `.gitattributes`.** `core.autocrlf` is `false`. Editing on Windows (especially via scripts that open files in text mode) can silently flip edited lines to CRLF, which bloats diffs to look like every line changed. Before committing a batch of HTML/CSS edits, sanity-check `git diff --stat` — if insertion/deletion counts look huge relative to the actual change, suspect line-ending drift and fix by rewriting the touched files in binary mode (`\r\n` → `\n`), not the whole repo (some vendored files, e.g. under `js/`/`fonts/`, are legitimately CRLF from history).
- **Never auto-open the site in a browser after edits.** Just describe the change in text; the user checks visually themselves. Ask first if visual verification genuinely seems necessary.
- **Mobile layouts must never allow horizontal (X-axis) scroll/drag**, on any page. Treat any element that would overflow the viewport width as a layout bug — shrink or reposition it (fix the source element; `overflow-x: hidden` on a wrapper is a last resort, not a fix).
