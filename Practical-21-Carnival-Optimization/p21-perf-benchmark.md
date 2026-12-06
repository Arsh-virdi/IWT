# Experiment 21: Responsive Verification & Asset Optimization Runbook

- **Component:** `p21-carnival-optimized.html` and `p21-carnival.css` (baseline snapshot: `before-snapshots/p21-before.html`)
- **Subject:** Campus Media Archive (`Arshpreet Singh`, Roll No. `2610990230`)
- **Browser / Viewport:** Chromium Device Mode tested at `360px` (smartphone), `768px` (tablet), and `1280px` (desktop)
- **Verification:** Cross-viewport overflow inspection, Network tab CSS caching check, and HTML5 media preload attribute audit

---

## Ticket P21-01: Fixed `960px` Container & Overflowing Image Floats

- **Symptom:** Viewports narrower than `960px` trigger horizontal scrolling, and `420px` floated thumbnails overflow `.media-card` containers without float clearing.
- **Root Cause:** `before-snapshots/p21-before.html` omits `<meta name="viewport">`, hardcodes `.fixed-shell { width: 960px; }`, and floats `.thumb-row img { float: left; width: 420px; }` with no `box-sizing: border-box` or clearfix.
- **Patch:** Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, enabled global `box-sizing: border-box` in `p21-carnival.css`, replaced `.fixed-shell` with `.shell { width: 100%; max-width: 1060px; margin: 0 auto; }`, and replaced `.thumb-row` floats with `.media-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.25rem; }`.

---

## Ticket P21-02: Split Inline Style Blocks Preventing Browser Caching

- **Symptom:** CSS rules are embedded directly inside HTML across two separate `<style>` elements, preventing independent browser caching across visits.
- **Root Cause:** `before-snapshots/p21-before.html` stores base rules and media-card rules inside duplicate inline `<style>` tags in `<head>`.
- **Patch:** Extracted and unified all styling tokens and layout rules into external `p21-carnival.css` linked from `p21-carnival-optimized.html`.

---

## Ticket P21-03: Unsized Images & Missing Fetch Priority Controls

- **Symptom:** Image slots collapse to zero height before decoding (inducing layout shift), and primary hero media shares default fetch priority with below-the-fold media.
- **Root Cause:** `assets/fest.jpg` and `assets/campus.jpg` in `before-snapshots/p21-before.html` lack `width`, `height`, and loading priority attributes.
- **Patch:** Added explicit `width="640" height="400"` on both `<img>` tags alongside `.media-card img { width: 100%; height: auto; aspect-ratio: 16 / 10; object-fit: cover; }`; added `fetchpriority="high"` on `assets/fest.jpg` and `loading="lazy"` on `assets/campus.jpg`.

---

## Ticket P21-04: Eager `preload="auto"` Audio & Video Streams

- **Symptom:** Page load eagerly downloads video and audio bytes even when the visitor never initiates playback.
- **Root Cause:** Both `<video>` (`assets/fest_clip.mp4`) and `<audio>` (`assets/campus_tour.wav`) specify `preload="auto"` in `before-snapshots/p21-before.html`.
- **Patch:** Updated both media elements in `p21-carnival-optimized.html` to `preload="metadata"` and added `width="640" height="360"` on `<video>` (paired with `width: 100%; height: auto;`) so only stream headers download on initial load.

---

## Verification Runbook

1. Open `p21-carnival-optimized.html` in Chromium DevTools Device Mode at `360px`, `768px`, and `1280px`; verify `.media-grid` adapts from multi-column rows to a single stacked column at `360px` with zero horizontal scrollbar.
2. Inspect the DevTools **Network** tab on initial and repeat loads; confirm `p21-carnival.css` loads as an external cacheable stylesheet and `assets/fest_clip.mp4` / `assets/campus_tour.wav` defer full media transfer until playback is triggered.
