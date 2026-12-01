# Week 1 Report: Translating Wireframes into a Static Web Page

## 1. Wireframe Analysis & Structural Breakdown
Before writing any markup, the wireframe concept was divided into five distinct horizontal bands to establish clear visual hierarchy:
1. Header Bar: Holds brand identity on the left, primary anchor links in the center, and quick action buttons on the right.
2. Hero Section: A two-column asymmetric split pairing the primary value proposition (left) with a structural UI preview container (right).
3. Core Services Grid: A three-column equal-width card grid highlighting key capabilities.
4. Approach & Metrics Split: A content-plus-stats layout balancing explanatory text with scannable numbers.
5. Conversion Banner & Footer: A high-contrast call-to-action block followed by a three-column navigation footer.

---

## 2. Semantic HTML Decisions
Instead of relying on generic `<div>` wrappers throughout the document, native HTML5 landmark tags were chosen to improve accessibility and code readability:
* `<header>` and `<nav>` isolate top-level navigation from main page content.
* `<main>` wraps the primary body sections so assistive technologies can skip repetitive header links.
* `<section>` groups thematic blocks (Hero, Services, Split Metrics, CTA), while `<article>` is used for individual feature cards since each card represents a self-contained piece of information.
* `<footer>` houses secondary site links and copyright metadata.

---

## 3. CSS Architecture & Layout Strategy
* CSS Custom Properties (`:root`): Color tokens, font families, border radii, and max container widths were centralized at the top of `style.css` so theme adjustments only require changing a single variable.
* Grid vs. Flexbox: CSS Grid was used for two-dimensional macro structures (`.hero-grid`, `.features-grid`, `.footer-grid`), whereas Flexbox was reserved for one-dimensional alignment inside navigation bars (`.nav-wrapper`) and button groups (`.hero-cta-group`).
* Fluid Typography: `clamp()` was applied to the main `<h1>` heading so font scaling remains smooth between mobile screens and desktop monitors without needing extra font-size breakpoints.

---

## 4. Challenges Encountered & Resolutions
* Challenge 1 — Header Crowding on Narrow Viewports:  On screens below `640px`, keeping the brand logo, three navigation links, and two action buttons on a single row caused wrapping and horizontal overflow.
  * Resolution:* Added a mobile media query at `640px` that hides secondary links and the secondary login button, preserving a clean single-row header with the brand logo and primary CTA button.
* Challenge 2 — Uneven Card Heights in the Services Section:  Varying paragraph lengths inside the three feature cards initially caused slight vertical misalignment at the bottom edges.
  * Resolution: Placed the cards inside a CSS Grid container (`grid-template-columns: repeat(3, 1fr)`), which automatically stretches grid items in the same row to equal heights.
