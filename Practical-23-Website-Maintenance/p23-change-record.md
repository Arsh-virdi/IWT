# Experiment 23: Post-Deployment Maintenance Tickets

- **Component:** `p23-maintained-club/index.html` (baseline snapshot: `before-snapshots/p23-before.html`)
- **Subject:** Chitkara CSE Workshop Portal (`2025` -> `2026-2027` cycle, Coordinator: `Arshpreet Singh`, Roll No. `2610990230`)
- **Browser / Viewport:** Desktop (`1280px`) and mobile (`<= 640px` breakpoint)
- **Verification:** Calendar content audit, fragment link resolution, WCAG AA link contrast check (`#fafaf8` on `#0f3d3e`), HTML tag balance check, and mobile header wrap test

---

## Ticket P23-01: Outdated 2025 Academic Cycle & Workshop Schedule

- **Symptom:** Portal header, `<title>`, and workshop bullet list still display `2025` semester dates (`February 2025` to `April 2025`) with no current-session footer.
- **Root Cause:** `before-snapshots/p23-before.html` was left unchanged after the 2025 academic cycle ended.
- **Patch:** Updated `<title>` and `.portal-header` subtitle to `Academic Session 2026-2027 | Maintained Edition`, added `.session-badge` (`2026-2027 Schedule`), updated `.workshop-list` entries to `August 2026` through `January 2027` (`Git Branching & Release Clinic`, `Semantic HTML5 Forms & Validation Lab`, `CSS Grid, Flexbox & Accessibility Audit`, `Bootstrap 5 & Static Hosting Deployment`), and added `<footer class="portal-footer">` displaying `Session 2026-2027`.

---

## Ticket P23-02: Broken Navigation Anchors & Plain-Text Contact Email

- **Symptom:** Clicking header navigation links (`#events-old`, `#contact-old`) performs no scroll action, and the coordinator email address is non-interactive plain text.
- **Root Cause:** `<nav>` anchors in `before-snapshots/p23-before.html` reference retired fragment IDs absent from `<main>`, and the email string is inside a bare `<p>` tag.
- **Patch:** Retargeted `.portal-nav` links to `#workshops` and `#contact` matching `<section id="workshops">` and `<section id="contact">`, and converted `arshpreet0230.becse26@chitkara.edu.in` into clickable `mailto:` links in both `#contact` and `.portal-footer`.

---

## Ticket P23-03: Unclosed `<li>` Tag & Fixed `880px` Main Layout

- **Symptom:** First schedule item leaves an unclosed `<li>` element in DOM parsing, and `main { width: 880px; }` overflows mobile screens without viewport scaling.
- **Root Cause:** `<li>Git Branching Clinic - February 2025` lacks `</li>`, `<head>` omits `<meta name="viewport">`, and `main` uses fixed `880px` width without `box-sizing: border-box` or media queries.
- **Patch:** Closed every `<li>` tag, added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, applied `*, *::before, *::after { box-sizing: border-box; }`, replaced fixed `880px` width with `.wrap { max-width: 960px; margin: 0 auto; }`, and added `@media (max-width: 640px)` to stack `.header-row` vertically and flex-expand `.portal-nav a`.

---

## Ticket P23-04: Low-Contrast Navigation Links & Missing Keyboard Focus Indicators

- **Symptom:** Header navigation text (`#64748b`) fails WCAG AA contrast against dark teal (`#0f3d3e`), `<nav>` has no accessible label, and focus outlines rely on inconsistent browser defaults.
- **Root Cause:** `nav a` in `before-snapshots/p23-before.html` sets `color: #64748b;` on `background-color: #0f3d3e;` with no `aria-label` or `:focus-visible` rule.
- **Patch:** Updated `.portal-nav a` color to `var(--sand)` (`#fafaf8`) on `var(--teal)` (`#0f3d3e`) with `min-height: 44px`, added `aria-label="Workshop portal navigation"` on `<nav>` and `aria-labelledby` on sections, and defined `:focus-visible { outline: 3px solid var(--amber); outline-offset: 2px; }`.
