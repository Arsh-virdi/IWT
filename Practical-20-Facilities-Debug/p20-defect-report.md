# Experiment 20: Markup Debugging & Defect Resolution Tickets

- **Component:** `p20-facilities-fixed.html` (baseline snapshot: `before-snapshots/p20-before.html`)
- **Subject:** Chitkara Engineering Wing (`Campus Facilities & Labs | Arshpreet Singh`, Roll No. `2610990230`)
- **Browser / Viewport:** Chromium desktop (`1280px`) and mobile (`360px`)
- **Verification:** HTML5 prologue check, CSS parser rule check, internal link target resolution, and Grid reflow inspection

---

## Ticket P20-01: Missing HTML5 Document Prologue & Viewport Metadata

- **Symptom:** Document renders in browser quirks mode with no declared language, character encoding, or mobile viewport scaling.
- **Root Cause:** `before-snapshots/p20-before.html` begins with bare `<html>` (omitting `<!DOCTYPE html>` and `lang`) and `<head>` omits `<meta charset>` and `<meta name="viewport">`.
- **Patch:** Added `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset="UTF-8">`, and `<meta name="viewport" content="width=device-width, initial-scale=1.0">` at the top of `p20-facilities-fixed.html`.

---

## Ticket P20-02: Misspelled CSS Property & Missing Declaration Semicolon

- **Symptom:** Body background fails to paint `#fafaf8`, and the following `color: #1e293b;` rule is ignored by the CSS parser.
- **Root Cause:** In `before-snapshots/p20-before.html`, the `body` ruleset contains `backgound: #fafaf8` (missing `r` in `background` and missing trailing `;`).
- **Patch:** Corrected the property to `background-color: var(--sand);` (using `--sand: #fafaf8`) with valid semicolon terminators across `:root` tokens (`--teal: #0f3d3e`, `--slate: #1e293b`, `--amber: #d97706`, `--surface: #ffffff`, `--border: #d6d3cd`, `--muted: #475569`) and enforced `box-sizing: border-box;` on `*`, `*::before`, and `*::after`.

---

## Ticket P20-03: Unclosed Heading Tag & Non-Semantic Containers

- **Symptom:** Heading font weight and scale bleed into subsequent paragraph text inside the first `.panel`, and the page exposes no landmark regions.
- **Root Cause:** `<h2>Campus Courtyard` in `before-snapshots/p20-before.html` lacks a closing `</h2>` tag, and `.topbar`, `.wrapper`, and `.panel` use generic `<div>` blocks.
- **Patch:** Closed all heading elements (`<h2 id="campus-heading">Campus Courtyard</h2>` and `<h2 id="facilities-heading">Debugged Facilities &amp; Markup Fixes</h2>`) and refactored layout wrappers into semantic `<header class="site-header">`, `<nav class="primary-nav" aria-label="Primary sections">`, `<main class="container">`, `<section class="panel-card">`, and `<footer class="site-footer">` landmarks.

---

## Ticket P20-04: Dead Fragment Anchor & Missing Target File Link

- **Symptom:** Clicking top navigation links either fails to scroll (`#faculties-old`) or triggers a missing-file navigation failure (`lab_missing.html`).
- **Root Cause:** `.topbar` anchors reference nonexistent `#faculties-old` and absent `lab_missing.html`.
- **Patch:** Updated `.primary-nav` links to valid section IDs `#campus` and `#facilities`, applied `min-height: 44px` hit areas, and added `:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }` for keyboard navigation.

---

## Ticket P20-05: Fixed `460px` Floats & Oversized `640px` Image Overflow

- **Symptom:** `640px`-wide `assets/campus.jpg` breaks past its `460px` floated `.panel` border, while `.wrapper` (`width: 920px`) collapses around `float: left` boxes and forces horizontal scrolling on narrow viewports.
- **Root Cause:** `.wrapper` hardcodes `width: 920px` without float clearing, `.panel` uses `width: 460px; float: left;`, and `.panel img` sets `width: 640px;` without a `height` attribute.
- **Patch:** Replaced floats with `.container { max-width: 1020px; margin: 0 auto; }` and `.split-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.25rem; }`; constrained `.panel-card img` to `width: 100%; height: auto; object-fit: cover;` and added explicit `width="640" height="400"` on `assets/campus.jpg`.
