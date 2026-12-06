# Experiment 24: Makerspace Capstone Integration Runbook

- **Component:** `p24-makerspace-capstone/index.html`
- **Subject:** Chitkara Makerspace & Project Hub (`Arshpreet Singh`, Roll No. `2610990230`, B.E. CSE 1st Year)
- **Stack:** Semantic HTML5, CSS3 custom properties, Bootstrap `5.3.3` (CDN CSS + Bundle JS), vanilla DOM JavaScript
- **Browser / Viewport:** Verified across mobile (`col-12`), tablet (`col-md-6`), and desktop (`col-lg-4` / `col-lg-7` + `col-lg-5`)
- **Verification:** Landmark and heading hierarchy check, Bootstrap collapse test, media dimension/loading attribute check, and `#booking-form` validation test

---

## 1. Integrated Architecture Specification

- **HTML5 Shell & Landmarks:** Declares `<!DOCTYPE html>`, `lang="en"`, `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, and `<link rel="icon" href="assets/favicon.ico">`. Organizes content across `<header>`, `<nav class="navbar ... maker-navbar" aria-label="Makerspace navigation">`, `<section id="hero-section">` (single `<h1>`), `<main>`, `<section id="benches">` (`<article class="card ... station-card">` for `Bay 01`, `Bay 02`, `Bay 03`), `<section id="schedule">`, `<section id="booking">`, and `<footer>`.
- **Bootstrap 5.3.3 & Custom CSS3 Tokens:** Combines collapsible Bootstrap Navbar (`#makerNav`), responsive 12-column grid, cards, `.table-responsive` schedule table (`#workshop-table` with `.table-head-teal`), and `.form-control` / `.form-select` controls with custom CSS variables (`--teal: #0f3d3e`, `--slate: #1e293b`, `--sand: #fafaf8`, `--amber: #d97706`, `--amber-deep: #b45309`).
- **Media Delivery & Sizing:** Hero image `assets/fest.jpg` includes `width="640" height="400"` and `fetchpriority="high"`; the three workbench card images (`assets/campus.jpg`, `assets/fest.jpg`, `assets/campus.jpg`) include `width="520" height="320"` and `loading="lazy"`.
- **Accessibility & Reduced Motion:** Enforces `:focus-visible { outline: 3px solid var(--amber) !important; outline-offset: 2px; }`, sets `min-height: 44px` on `.btn-maker`, and disables card/button hover transitions and transforms inside `@media (prefers-reduced-motion: reduce)`.
- **Form Validation Handler (`#booking-form`):** Attaches a `submit` listener to `#booking-form` (`novalidate`) that trims `#bookerName`, `#bookerRoll`, `#bookerEmail`, `#workshopChoice`, and `#projectGoal`; renders `.alert-danger` in `#booking-feedback` (`role="alert"`) when required fields or `@` are missing, or renders `.alert-success` with the reservation confirmation and resets `#projectGoal`.

---

## 2. Verification & Deployment Runbook

1. Confirm local media assets (`assets/favicon.ico`, `assets/fest.jpg`, `assets/campus.jpg`) exist at relative paths inside `p24-makerspace-capstone/` for static hosting on GitHub Pages.
2. Resize viewport below the `lg` breakpoint in DevTools and verify `.navbar-toggler` toggles `#makerNav`, `.station-card` items stack cleanly, and `#workshop-table` scrolls inside `.table-responsive` without page overflow.
3. Submit `#booking-form` with an empty `#projectGoal` to confirm `.alert-danger` renders in `#booking-feedback`, then submit all fields to confirm `.alert-success` displays the student name, roll number, selected bay session, and university email.
