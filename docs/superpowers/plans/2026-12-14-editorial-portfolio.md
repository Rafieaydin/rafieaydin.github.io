# Editorial Engineer Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the legacy multi-file portfolio with a single, self-contained `index.html` implementing the "Editorial Engineer" design system on the `redesign` branch, remove confirmed legacy assets while preserving screenshots and `CV_ID.pdf`, and verify everything across desktop, mobile, dark mode, and reduced-motion viewports.

**Architecture:** One semantic HTML5 document (`index.html`) styled via CSS custom properties + Tailwind Play CDN + Google Fonts (`Instrument Serif`, `Geist`, `Geist Mono`), enhanced with an inline `<head>` no-flash theme initializer, pure CSS/inline SVG architectural project previews, and progressive-enhancement vanilla ES6+ JavaScript powered by GSAP 3, ScrollTrigger, and Lenis via CDN with full native fallbacks.

**Tech Stack:** HTML5, Tailwind CSS Play CDN, CSS Custom Properties, Google Fonts (`Instrument Serif`, `Geist`, `Geist Mono`), Inline SVG, Vanilla ES6+ JavaScript, GSAP 3.12.5 + ScrollTrigger 3.12.5, Lenis 1.1.14, Python `http.server` + Node.js for verification.

**Spec:** [2026-12-14-editorial-portfolio-design.md](../specs/2026-12-14-editorial-portfolio-design.md)

## Global Constraints

- **Branch:** Work exclusively on `redesign`. Do not touch `main`.
- **Light Mode Palette (`:root`):** `--bg: #FAFAFA`, `--surface: #F2F2F4`, `--ink: #111113`, `--muted: #5C5C64`, `--border: rgba(17, 17, 19, 0.14)`.
- **Dark Mode Palette (`[data-theme="dark"]`):** `--bg: #0B0B0D`, `--surface: #141417`, `--ink: #F4F4F6`, `--muted: #92929C`, `--border: rgba(244, 244, 246, 0.14)`.
- **Single Accent:** `--accent: #FF4A1C`, `--accent-ink: #FFFFFF`. Used strictly for the pulsing availability dot, the italic hero word `Yuhnpa`, marquee asterisks, interactive hover/focus states, custom cursor pill/text, and `::selection`.
- **Hero Typography & Copy:** Line 1 `Rafie Aydin Ihsan`; Line 2 `a.k.a. ` followed by italic accent `Yuhnpa`. Scale: `clamp(3.5rem, 12vw, 11rem)`, `letter-spacing: -0.04em`, `line-height: 0.9`.
- **CV Download Links:** Top bar AND Contact/Footer `Download CV` links MUST use `href="CV_ID.pdf" download`.
- **About Reveal Accessibility:** Keep the real paragraph text directly inside `<p id="about-reveal">`, wrap words in `<span>` elements for scroll-scrubbed opacity reveal, and **do NOT** attach `aria-label` to `<p id="about-reveal">`.
- **Currently Tile:** Text MUST be `"Open to backend & full-stack roles"` only — no claims about current projects or ongoing builds.
- **Factual Copy Only:** Zero invented metrics anywhere in Selected Work, About, or Experience.
- **Absolute SEO URLs:** `<link rel="canonical" href="https://rafieaydin.github.io/">`, `<meta property="og:url" content="https://rafieaydin.github.io/">`, `<meta property="og:image" content="https://rafieaydin.github.io/Assets/image/portfolio-share.jpeg">`.
- **Hard Bans:** No gradients, gradient text, glassmorphism, glowing blobs, or neon-on-navy; no Inter, Roboto, or Poppins; no emoji icons (inline SVGs only); no `"Hi, I'm ___"` hero; no centered-everything layout; no shadowed card grids; no generic filler (`passionate`, `crafting digital experiences`, `turning ideas into reality`, `innovative solutions`); no lorem ipsum; no stock photos.
- **Motion & Reduced Motion:** Easing `cubic-bezier(0.16, 1, 0.3, 1)`, durations `400–800ms`. Custom cursor and hover-follow preview disabled on touch/coarse pointers. `prefers-reduced-motion: reduce` disables Lenis, GSAP animations, marquee scrolling, pulsing dot, custom cursor, hover preview, and magnetic transforms.
- **Final User Deliverable (after verification):** 5 short bullets explaining design decisions, the complete `index.html` in one code block, and 3 optional next improvements.

---

## File Structure Map

| Action | Path | Purpose |
| --- | --- | --- |
| Delete | `Assets/css/`, `Assets/js/`, `Assets/lib/`, `Assets/fonts/`, `Assets/moments/`, `Assets/c` | Remove confirmed legacy stylesheets, scripts, FontAwesome bundle, old Red Hat fonts, scroll-moments modules, and 0-byte stray file |
| Delete | `package.json`, `package-lock.json`, `node_modules/` | Remove unused `aos` npm package and lockfile |
| Keep & Track | `CV_ID.pdf`, `Assets/image/*` (including `portfolio-share.jpeg`), `Assets/image2.jpeg`, `Assets/image3.jpeg`, `Assets/logo2.jpeg` | Preserve all screenshots and CV; stage untracked `CV_ID.pdf` and `Assets/image/*` so `https://rafieaydin.github.io/` resolves them live |
| Replace | `index.html` | Self-contained single-file editorial portfolio |

---

### Task 1: Legacy Asset Cleanup & Preservation of Required Assets

**Files:**
- Delete: `Assets/css/`, `Assets/js/`, `Assets/lib/`, `Assets/fonts/`, `Assets/moments/`, `Assets/c`, `package.json`, `package-lock.json`, `node_modules/`
- Keep & Stage: `CV_ID.pdf`, `Assets/image/portfolio-share.jpeg`, `Assets/image/frappe.png`, `Assets/image/humic.png` (and all other existing screenshots in `Assets/image/`)

**Interfaces:**
- Produces clean repository state where `CV_ID.pdf` and `Assets/image/portfolio-share.jpeg` are committed and ready for `index.html` references.

- [ ] **Step 1: Verify pre-cleanup paths exist before removal**

Run in PowerShell:
```powershell
@("Assets/css", "Assets/js", "Assets/lib", "Assets/fonts", "Assets/moments", "Assets/c", "package.json", "package-lock.json", "node_modules", "CV_ID.pdf", "Assets/image/portfolio-share.jpeg") | ForEach-Object { "$_ : $(Test-Path $_)" }
```
Expected: All paths report `True` (at minimum the preserved paths and existing legacy folders).

- [ ] **Step 2: Delete confirmed legacy directories and files (preserving `Assets/image/` and root image/PDF files)**

Run in PowerShell:
```powershell
$toRemove = @(
  "Assets/css",
  "Assets/js",
  "Assets/lib",
  "Assets/fonts",
  "Assets/moments",
  "Assets/c",
  "package.json",
  "package-lock.json",
  "node_modules"
)
foreach ($item in $toRemove) {
  if (Test-Path $item) {
    Remove-Item -LiteralPath $item -Recurse -Force
  }
}
```

- [ ] **Step 3: Verify deletions succeeded and preserved assets are untouched**

Run in PowerShell:
```powershell
$removed = @("Assets/css", "Assets/js", "Assets/lib", "Assets/fonts", "Assets/moments", "Assets/c", "package.json", "package-lock.json", "node_modules")
$kept = @("CV_ID.pdf", "Assets/image/portfolio-share.jpeg", "Assets/image/frappe.png", "Assets/image/humic.png", "Assets/image/umkm2.png", "Assets/image2.jpeg", "Assets/image3.jpeg", "Assets/logo2.jpeg")
$removed | ForEach-Object { if (Test-Path $_) { throw "Still exists: $_" } }
$kept | ForEach-Object { if (-not (Test-Path $_)) { throw "Missing preserved file: $_" } }
Write-Output "CLEANUP_VERIFIED"
```
Expected: Output ends with `CLEANUP_VERIFIED`.

- [ ] **Step 4: Stage deletions and preserved untracked assets, then commit**

Note: On Windows in sandboxed environments, `.git` index locking may require running outside the sandbox if `Permission denied` occurs.

```bash
git add -A Assets/ package.json package-lock.json CV_ID.pdf
git status --short
git commit -m "chore: remove legacy assets and track CV and portfolio images"
```
Expected: Commit succeeds on branch `redesign`, `index.html` and `docs/` are clean/unchanged by this commit, and `CV_ID.pdf` + `Assets/image/*` are tracked.

---

### Task 2: Build Semantic Markup, Visual System & All 7 Sections in `index.html`

**Files:**
- Replace: `index.html`

**Interfaces:**
- Produces exact DOM hooks and data attributes consumed by Task 3 JavaScript:
  - `#theme-color-meta` (`<meta name="theme-color">`)
  - `#theme-toggle` (`button[aria-pressed][aria-label="Toggle color theme"]` with `.icon-sun` and `.icon-moon`)
  - `#wib-clock` (`<time id="wib-clock">` displaying `HH:MM:SS WIB`)
  - `#work-preview-layer` containing `.work-preview-card[data-preview-id="01"|"02"|"03"]`
  - `.work-row[data-preview="01"|"02"|"03"]` containing `button.work-trigger[aria-expanded][aria-controls="work-panel-01..03"]` and `.work-accordion#work-panel-01..03`
  - `#about-reveal` (`<p id="about-reveal">` with raw text and NO `aria-label` attribute)
  - `[data-reveal-section]` (section entrance targets)
  - `.reveal-line` > `.reveal-inner` (hero clip-mask line reveals)
  - `[data-magnetic]` (subtle cursor-pull buttons/links)
  - `[data-cursor="View"|"Open"|"Mail"|"Top"|"Toggle"|"CV"]` (custom cursor context labels)
  - `#custom-cursor` + `#custom-cursor-label`
  - `#back-to-top` (`<a id="back-to-top" href="#top">` or `<button>`)
  - `#current-year` (`<span id="current-year">`)

- [ ] **Step 1: Write the complete semantic HTML + CSS + no-flash theme initializer to `index.html`**

Replace `c:\Users\Rafie\Documents\sites\rafieaydin.github.io\index.html` with the following complete markup and styling (Task 3 will insert the deferred CDN libraries and interactive JS right before `</body>`):

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Rafie Aydin Ihsan (Yuhnpa) — Backend &amp; Full-Stack Software Engineer</title>
  <meta name="description" content="Portfolio of Rafie Aydin Ihsan (Yuhnpa), a Software Engineering graduate from Telkom University building backend systems and full-stack applications in Depok, Indonesia.">
  <meta id="theme-color-meta" name="theme-color" content="#FAFAFA">

  <!-- Canonical & Open Graph (absolute URLs on rafieaydin.github.io) -->
  <link rel="canonical" href="https://rafieaydin.github.io/">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://rafieaydin.github.io/">
  <meta property="og:title" content="Rafie Aydin Ihsan (Yuhnpa) — Backend &amp; Full-Stack Software Engineer">
  <meta property="og:description" content="Backend and full-stack engineering work by Rafie Aydin Ihsan (Yuhnpa), Telkom University Software Engineering graduate based in Depok, Indonesia.">
  <meta property="og:image" content="https://rafieaydin.github.io/Assets/image/portfolio-share.jpeg">
  <meta property="og:image:alt" content="Rafie Aydin Ihsan — Backend &amp; Full-Stack Software Engineer">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Rafie Aydin Ihsan (Yuhnpa) — Backend &amp; Full-Stack Software Engineer">
  <meta name="twitter:description" content="Backend systems, Laravel, Go, Frappe HRMS, and full-stack applications.">
  <meta name="twitter:image" content="https://rafieaydin.github.io/Assets/image/portfolio-share.jpeg">

  <!-- Inline SVG Favicon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='4' fill='%23111113'/%3E%3Ctext x='12' y='44' font-family='Georgia,serif' font-style='italic' font-size='36' fill='%23FAFAFA'%3ER%3C/text%3E%3Ccircle cx='48' cy='42' r='6' fill='%23FF4A1C'/%3E%3C/svg%3E">

  <!-- No-flash theme initialization -->
  <script>
    (function () {
      try {
        var saved = localStorage.getItem('theme');
        var prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
        var isDark = saved ? saved === 'dark' : prefersDark;
        var meta = document.getElementById('theme-color-meta');
        if (isDark) {
          document.documentElement.setAttribute('data-theme', 'dark');
          if (meta) meta.setAttribute('content', '#0B0B0D');
        } else {
          document.documentElement.removeAttribute('data-theme');
          if (meta) meta.setAttribute('content', '#FAFAFA');
        }
      } catch (e) {}
    })();
  </script>

  <!-- Google Fonts: Instrument Serif, Geist, Geist Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Geist+Mono:wght@400;500&family=Geist:wght@400;500&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">

  <!-- Tailwind Play CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Instrument Serif"', 'Georgia', 'serif'],
            sans: ['"Geist"', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['"Geist Mono"', 'ui-monospace', 'SFMono-Regular', 'monospace']
          }
        }
      }
    };
  </script>

  <style>
    /* ==========================================================================
       Design System Variables — Refined Monochrome + Single Accent (#FF4A1C)
       ========================================================================== */
    :root {
      --bg: #FAFAFA;
      --surface: #F2F2F4;
      --ink: #111113;
      --muted: #5C5C64;
      --border: rgba(17, 17, 19, 0.14);
      --accent: #FF4A1C;
      --accent-ink: #FFFFFF;

      --font-display: "Instrument Serif", Georgia, serif;
      --font-sans: "Geist", system-ui, -apple-system, sans-serif;
      --font-mono: "Geist Mono", ui-monospace, SFMono-Regular, monospace;

      --radius: 2px;
      --radius-max: 4px;
      --gutter: clamp(1.25rem, 4vw, 3.5rem);
      --container-max: 90rem;
      --section-pad: clamp(4.5rem, 9vw, 8.5rem);
      --ease-editorial: cubic-bezier(0.16, 1, 0.3, 1);
      --dur-fast: 400ms;
      --dur-med: 600ms;
      --dur-slow: 800ms;
    }

    [data-theme="dark"] {
      --bg: #0B0B0D;
      --surface: #141417;
      --ink: #F4F4F6;
      --muted: #92929C;
      --border: rgba(244, 244, 246, 0.14);
    }

    /* Base & Typography */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 5.5rem;
      background-color: var(--bg);
      color: var(--ink);
    }

    body {
      margin: 0;
      background-color: var(--bg);
      color: var(--ink);
      font-family: var(--font-sans);
      -webkit-font-smoothing: antialiased;
      text-rendering: optimizeLegibility;
      overflow-x: clip;
      transition: background-color var(--dur-fast) var(--ease-editorial), color var(--dur-fast) var(--ease-editorial);
    }

    ::selection {
      background-color: var(--accent);
      color: var(--accent-ink);
    }

    :focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 3px;
      border-radius: var(--radius);
    }

    .container-editorial {
      width: min(100% - (var(--gutter) * 2), var(--container-max));
      margin-inline: auto;
    }

    .hairline-t { border-top: 1px solid var(--border); }
    .hairline-b { border-bottom: 1px solid var(--border); }
    .hairline-all { border: 1px solid var(--border); }

    /* Subtle Film-Grain Overlay (SVG feTurbulence, ~3.5% opacity) */
    .film-grain {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 60;
      opacity: 0.035;
      mix-blend-mode: multiply;
    }

    [data-theme="dark"] .film-grain {
      opacity: 0.045;
      mix-blend-mode: screen;
    }

    /* Skip Link */
    .skip-link {
      position: fixed;
      top: -100%;
      left: var(--gutter);
      z-index: 100;
      background: var(--ink);
      color: var(--bg);
      padding: 0.5rem 0.875rem;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      border-radius: var(--radius);
      transition: top 150ms ease;
    }

    .skip-link:focus {
      top: 0.75rem;
    }

    /* Top Bar Nav Scroll Strip on Mobile */
    .nav-strip {
      scrollbar-width: none;
      -ms-overflow-style: none;
    }
    .nav-strip::-webkit-scrollbar {
      display: none;
    }

    /* Theme Toggle Icon Visibility */
    .icon-sun { display: none; }
    .icon-moon { display: block; }
    [data-theme="dark"] .icon-sun { display: block; }
    [data-theme="dark"] .icon-moon { display: none; }

    /* Hero Display Scale */
    .hero-display {
      font-family: var(--font-display);
      font-size: clamp(3.5rem, 12vw, 11rem);
      line-height: 0.9;
      letter-spacing: -0.04em;
      font-weight: 400;
    }

    .reveal-line {
      display: block;
      overflow: hidden;
      padding-bottom: 0.08em;
      margin-bottom: -0.08em;
    }

    .reveal-inner {
      display: inline-block;
      will-change: transform, opacity;
    }

    /* Pulsing Availability Dot */
    .status-dot {
      position: relative;
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 9999px;
      background-color: var(--accent);
      flex-shrink: 0;
    }

    .status-dot::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: var(--accent);
      animation: pulse-ring 2.2s var(--ease-editorial) infinite;
    }

    @keyframes pulse-ring {
      0% { transform: scale(1); opacity: 0.75; }
      75%, 100% { transform: scale(2.6); opacity: 0; }
    }

    /* Stack Marquee */
    .marquee-viewport {
      overflow: hidden;
      user-select: none;
    }

    .marquee-track {
      display: flex;
      width: max-content;
      will-change: transform;
      animation: marquee-scroll 34s linear infinite;
    }

    .marquee-viewport:hover .marquee-track,
    .marquee-viewport:focus-within .marquee-track {
      animation-play-state: paused;
    }

    @keyframes marquee-scroll {
      0% { transform: translate3d(0, 0, 0); }
      100% { transform: translate3d(-50%, 0, 0); }
    }

    /* Selected Work Editorial List & Accordion */
    .work-row {
      position: relative;
      transition: background-color var(--dur-fast) var(--ease-editorial);
    }

    .work-trigger {
      transition: transform var(--dur-fast) var(--ease-editorial), color var(--dur-fast) var(--ease-editorial);
    }

    @media (hover: hover) and (pointer: fine) {
      .work-row:hover .work-trigger {
        transform: translateX(0.65rem);
      }
      .work-row:hover .work-index,
      .work-row:hover .work-title {
        color: var(--accent);
      }
    }

    .work-accordion {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows var(--dur-med) var(--ease-editorial);
    }

    .work-accordion[data-open="true"] {
      grid-template-rows: 1fr;
    }

    .work-accordion-inner {
      overflow: hidden;
    }

    .work-plus-v {
      transition: transform var(--dur-fast) var(--ease-editorial), opacity var(--dur-fast) var(--ease-editorial);
      transform-origin: center;
    }

    .work-trigger[aria-expanded="true"] .work-plus-v {
      transform: scaleY(0);
      opacity: 0;
    }

    /* Cursor-Follow Project Preview Panel (desktop fine-pointer only) */
    .work-preview-layer {
      position: fixed;
      top: 0;
      left: 0;
      width: 310px;
      pointer-events: none;
      z-index: 45;
      opacity: 0;
      transform: translate3d(-999px, -999px, 0) scale(0.96);
      transition: opacity 280ms var(--ease-editorial), transform 280ms var(--ease-editorial);
      display: none;
    }

    @media (hover: hover) and (pointer: fine) {
      .work-preview-layer {
        display: block;
      }
    }

    .work-preview-layer.is-active {
      opacity: 1;
    }

    .work-preview-card {
      display: none;
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-max);
      padding: 1rem;
    }

    .work-preview-card.is-visible {
      display: block;
    }

    /* About Word Reveal */
    .about-word {
      display: inline;
      opacity: 0.2;
      transition: opacity 200ms linear;
    }

    /* Contact Giant Email Underline */
    .contact-email-link {
      position: relative;
      display: inline-block;
      font-family: var(--font-display);
      font-size: clamp(2.1rem, 7.6vw, 7.25rem);
      line-height: 0.96;
      letter-spacing: -0.035em;
      word-break: break-word;
      transition: color var(--dur-fast) var(--ease-editorial);
    }

    .contact-email-link::after {
      content: "";
      position: absolute;
      left: 0;
      right: 0;
      bottom: -0.06em;
      height: 2px;
      background-color: var(--accent);
      transform: scaleX(0);
      transform-origin: left center;
      transition: transform var(--dur-med) var(--ease-editorial);
    }

    .contact-email-link:hover,
    .contact-email-link:focus-visible {
      color: var(--accent);
    }

    .contact-email-link:hover::after,
    .contact-email-link:focus-visible::after {
      transform: scaleX(1);
    }

    /* Custom Cursor (pointer: fine only) */
    .custom-cursor {
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      z-index: 70;
      display: none;
      align-items: center;
      justify-content: center;
      min-width: 10px;
      height: 10px;
      padding: 0;
      border-radius: 9999px;
      background-color: var(--ink);
      color: var(--bg);
      font-family: var(--font-mono);
      font-size: 0.6875rem;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      opacity: 0;
      transform: translate3d(-100px, -100px, 0);
      transition:
        width 260ms var(--ease-editorial),
        height 260ms var(--ease-editorial),
        padding 260ms var(--ease-editorial),
        background-color 260ms var(--ease-editorial),
        color 260ms var(--ease-editorial),
        opacity 200ms ease;
    }

    @media (hover: hover) and (pointer: fine) {
      .custom-cursor {
        display: inline-flex;
      }
    }

    .custom-cursor.is-labeled {
      height: 28px;
      padding: 0 11px;
      background-color: var(--accent);
      color: var(--accent-ink);
    }

    .custom-cursor:not(.is-labeled) #custom-cursor-label {
      display: none;
    }

    /* Magnetic Transition */
    [data-magnetic] {
      transition: transform var(--dur-fast) var(--ease-editorial);
      will-change: transform;
    }

    /* Reduced Motion Guard */
    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .status-dot::after,
      .marquee-track {
        animation: none !important;
      }
      .work-trigger,
      .work-accordion,
      .work-plus-v,
      .contact-email-link::after,
      [data-magnetic] {
        transition: none !important;
      }
      .work-preview-layer,
      .custom-cursor {
        display: none !important;
      }
      .about-word {
        opacity: 1 !important;
      }
    }
  </style>
</head>

<body id="top" class="font-sans antialiased selection:bg-[var(--accent)] selection:text-[var(--accent-ink)]">
  <a href="#main" class="skip-link">Skip to content</a>

  <!-- Film-Grain SVG Overlay -->
  <svg class="film-grain" aria-hidden="true" width="100%" height="100%">
    <filter id="editorial-noise">
      <feTurbulence type="fractalNoise" baseFrequency="0.82" numOctaves="3" stitchTiles="stitch"></feTurbulence>
    </filter>
    <rect width="100%" height="100%" filter="url(#editorial-noise)"></rect>
  </svg>

  <!-- Custom Cursor -->
  <div id="custom-cursor" class="custom-cursor" aria-hidden="true">
    <span id="custom-cursor-label" class="sr-only"></span>
  </div>

  <!-- ========================================================================
       1. TOP BAR (Sticky, full-width, 1px bottom border, not a floating pill)
       ======================================================================== -->
  <header class="sticky top-0 z-40 w-full bg-[var(--bg)] hairline-b">
    <div class="container-editorial py-3.5 md:py-4">
      <div class="flex flex-wrap items-center justify-between gap-x-4 gap-y-2.5">
        <!-- Left: Identity -->
        <a href="#top" class="font-sans text-sm font-medium tracking-tight text-[var(--ink)] hover:text-[var(--accent)] transition-colors">
          Rafie Aydin <span class="text-[var(--muted)] font-normal">— Software Engineer</span>
        </a>

        <!-- Center: Live Jakarta Clock (WIB) -->
        <div class="font-mono text-xs tracking-wider text-[var(--muted)] tabular-nums order-3 md:order-2 w-full md:w-auto flex items-center justify-between md:justify-center gap-4 pt-2 md:pt-0 hairline-t md:border-t-0">
          <div class="flex items-center gap-2">
            <span class="uppercase text-[11px]">Jakarta</span>
            <time id="wib-clock" datetime="">--:--:-- WIB</time>
          </div>
        </div>

        <!-- Right: Nav Links + Download CV + Theme Toggle -->
        <div class="flex items-center gap-3 md:gap-5 order-2 md:order-3">
          <nav aria-label="Primary" class="hidden md:flex items-center gap-5 text-sm">
            <a href="#work" class="hover:text-[var(--accent)] transition-colors">Work</a>
            <a href="#about" class="hover:text-[var(--accent)] transition-colors">About</a>
            <a href="#experience" class="hover:text-[var(--accent)] transition-colors">Experience</a>
            <a href="#contact" class="hover:text-[var(--accent)] transition-colors">Contact</a>
          </nav>

          <a href="CV_ID.pdf" download
             data-magnetic
             data-cursor="CV"
             class="hidden sm:inline-flex items-center gap-1.5 font-mono text-xs uppercase tracking-wider px-3 py-1.5 hairline-all rounded-[2px] hover:border-[var(--accent)] hover:text-[var(--accent)] transition-colors">
            <span>Download CV</span>
            <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="M8 2.5v8.25m0 0L4.5 7.25M8 10.75l3.5-3.5M3 13.5h10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
            </svg>
          </a>

          <button id="theme-toggle"
                  type="button"
                  data-magnetic
                  data-cursor="Toggle"
                  aria-label="Toggle color theme"
                  aria-pressed="false"
                  class="inline-flex items-center justify-center w-9 h-9 hairline-all rounded-[2px] text-[var(--ink)] hover:border-[var(--accent)] hover:text-[var(--accent)] transition-colors">
            <svg class="icon-moon" width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M20.354 15.354A9 9 0 0 1 8.646 3.646 9.003 9.003 0 0 0 12 21a9.003 9.003 0 0 0 8.354-5.646Z" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            <svg class="icon-sun" width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <circle cx="12" cy="12" r="4" stroke="currentColor" stroke-width="1.6"/>
              <path d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32 1.41 1.41M2 12h2m16 0h2M4.93 19.07l1.41-1.41m11.32-11.32 1.41-1.41" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Horizontal Nav Strip (hamburger-free) -->
      <nav aria-label="Mobile navigation" class="md:hidden nav-strip flex items-center gap-5 overflow-x-auto pt-2.5 mt-2.5 hairline-t text-xs font-mono uppercase tracking-wider whitespace-nowrap">
        <a href="#work" class="py-1 hover:text-[var(--accent)]">Work</a>
        <a href="#about" class="py-1 hover:text-[var(--accent)]">About</a>
        <a href="#experience" class="py-1 hover:text-[var(--accent)]">Experience</a>
        <a href="#contact" class="py-1 hover:text-[var(--accent)]">Contact</a>
        <a href="CV_ID.pdf" download class="py-1 text-[var(--accent)]">Download CV</a>
      </nav>
    </div>
  </header>

  <main id="main" tabindex="-1">
    <!-- ======================================================================
         2. HERO
         ====================================================================== -->
    <section aria-labelledby="hero-heading" class="pt-12 pb-10 md:pt-20 md:pb-14">
      <div class="container-editorial">
        <h1 id="hero-heading" class="hero-display text-[var(--ink)]">
          <span class="reveal-line"><span class="reveal-inner">Rafie Aydin Ihsan</span></span>
          <span class="reveal-line"><span class="reveal-inner">a.k.a. <em class="italic text-[var(--accent)]">Yuhnpa</em></span></span>
        </h1>

        <div class="mt-8 md:mt-12 pt-6 hairline-t grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
          <!-- Status Mono Line -->
          <div class="md:col-span-6 flex items-center gap-3 font-mono text-xs md:text-sm tracking-wide text-[var(--muted)]">
            <span class="status-dot" aria-hidden="true"></span>
            <p class="m-0">
              Backend &amp; Full-Stack Engineer — Depok, ID — <span class="text-[var(--ink)] font-medium">Available for work</span>
            </p>
          </div>

          <!-- Direct Human Statement -->
          <div class="md:col-span-6 md:pl-8">
            <p class="text-lg md:text-2xl leading-snug tracking-tight text-[var(--ink)] max-w-xl">
              I build reliable backend systems, structured APIs, and internal enterprise applications designed to hold up under everyday operational use.
            </p>
          </div>
        </div>

        <!-- Bottom Hero Baseline + Scroll Cue -->
        <div class="mt-14 md:mt-20 flex items-center justify-between font-mono text-xs text-[var(--muted)]">
          <span>-6.4025° S, 106.8186° E</span>
          <a href="#work" class="inline-flex items-center gap-2 hover:text-[var(--accent)] transition-colors" data-cursor="Scroll">
            <span>Scroll to selected work</span>
            <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="M8 3v10m0 0-3.5-3.5M8 13l3.5-3.5" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
            </svg>
          </a>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         3. STACK MARQUEE
         ====================================================================== -->
    <section aria-label="Technical stack ticker" class="hairline-t hairline-b py-5 md:py-7 bg-[var(--surface)]">
      <div class="marquee-viewport">
        <div class="marquee-track font-display text-3xl md:text-5xl tracking-tight text-[var(--ink)]">
          <div class="flex items-center gap-6 md:gap-10 pr-6 md:pr-10">
            <span>PHP</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Go</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Laravel</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Gin</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Frappe</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>React</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Vue</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Redis</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>SQL</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
            <span>Linux</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl" aria-hidden="true">*</span>
          </div>
          <div class="flex items-center gap-6 md:gap-10 pr-6 md:pr-10" aria-hidden="true">
            <span>PHP</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Go</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Laravel</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Gin</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Frappe</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>React</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Vue</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Redis</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>SQL</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
            <span>Linux</span><span class="text-[var(--accent)] font-mono text-xl md:text-2xl">*</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         4. SELECTED WORK (Numbered Editorial List + Cursor Follow SVG Preview + Accordion)
         ====================================================================== -->
    <section id="work" aria-labelledby="work-heading" class="py-16 md:py-28" data-reveal-section>
      <div class="container-editorial">
        <div class="flex items-baseline justify-between pb-6 hairline-b">
          <h2 id="work-heading" class="font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
            (01) Selected Work
          </h2>
          <span class="font-mono text-xs text-[var(--muted)]">2022 — 2026</span>
        </div>

        <ol class="m-0 p-0 list-none">
          <!-- Item 01 -->
          <li class="work-row hairline-b" data-preview="01">
            <button type="button"
                    class="work-trigger w-full py-7 md:py-10 text-left flex flex-col md:flex-row md:items-baseline justify-between gap-4 cursor-pointer"
                    aria-expanded="false"
                    aria-controls="work-panel-01"
                    data-cursor="View">
              <div class="flex items-baseline gap-4 md:gap-8">
                <span class="work-index font-mono text-xs md:text-sm text-[var(--muted)] transition-colors">01</span>
                <span class="work-title font-display text-3xl sm:text-5xl md:text-6xl tracking-tight text-[var(--ink)] transition-colors">
                  HRMS Customization (Frappe)
                </span>
              </div>
              <div class="flex items-center justify-between md:justify-end gap-6 pl-7 md:pl-0 font-mono text-xs text-[var(--muted)]">
                <span>Frappe · Python · MariaDB</span>
                <span class="text-[var(--ink)]">2025</span>
                <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                  <path d="M3 8h10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                  <path class="work-plus-v" d="M8 3v10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                </svg>
              </div>
            </button>

            <div id="work-panel-01" class="work-accordion" data-open="false">
              <div class="work-accordion-inner">
                <div class="pb-8 pl-7 md:pl-14 pr-4 grid grid-cols-1 md:grid-cols-12 gap-6">
                  <p class="md:col-span-8 text-base md:text-lg leading-relaxed text-[var(--muted)]">
                    Extended open-source Frappe HRMS with Employee, Department, and Org Chart modules at PT Pos Indonesia to match internal organizational structure and reporting hierarchies.
                  </p>
                  <div class="md:col-span-4 flex flex-col items-start md:items-end justify-between gap-3 font-mono text-xs">
                    <span class="text-[var(--muted)]">PT Pos Indonesia · Culture Management Division</span>
                    <span class="text-[var(--ink)]">Internal enterprise deployment</span>
                  </div>
                </div>
              </div>
            </div>
          </li>

          <!-- Item 02 -->
          <li class="work-row hairline-b" data-preview="02">
            <button type="button"
                    class="work-trigger w-full py-7 md:py-10 text-left flex flex-col md:flex-row md:items-baseline justify-between gap-4 cursor-pointer"
                    aria-expanded="false"
                    aria-controls="work-panel-02"
                    data-cursor="View">
              <div class="flex items-baseline gap-4 md:gap-8">
                <span class="work-index font-mono text-xs md:text-sm text-[var(--muted)] transition-colors">02</span>
                <span class="work-title font-display text-3xl sm:text-5xl md:text-6xl tracking-tight text-[var(--ink)] transition-colors">
                  Sekolahan ID
                </span>
              </div>
              <div class="flex items-center justify-between md:justify-end gap-6 pl-7 md:pl-0 font-mono text-xs text-[var(--muted)]">
                <span>Laravel · PHP · MySQL · REST</span>
                <span class="text-[var(--ink)]">2022</span>
                <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                  <path d="M3 8h10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                  <path class="work-plus-v" d="M8 3v10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                </svg>
              </div>
            </button>

            <div id="work-panel-02" class="work-accordion" data-open="false">
              <div class="work-accordion-inner">
                <div class="pb-8 pl-7 md:pl-14 pr-4 grid grid-cols-1 md:grid-cols-12 gap-6">
                  <p class="md:col-span-8 text-base md:text-lg leading-relaxed text-[var(--muted)]">
                    Built backend services and RESTful endpoints in Laravel for a job-seeker and local UMKM platform in Cimahi, handling data models and server-side workflows.
                  </p>
                  <div class="md:col-span-4 flex flex-wrap md:flex-col items-start md:items-end justify-end gap-3 font-mono text-xs">
                    <a href="http://umkmcimahi.com/" target="_blank" rel="noopener noreferrer"
                       data-cursor="Open"
                       class="inline-flex items-center gap-1.5 text-[var(--ink)] hover:text-[var(--accent)] transition-colors">
                      <span>UMKM Cimahi</span>
                      <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                        <path d="M4.5 11.5 11.5 4.5m0 0H5.75m5.75 0v5.75" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                      </svg>
                    </a>
                    <a href="https://github.com/Rafieaydin" target="_blank" rel="noopener noreferrer"
                       data-cursor="Open"
                       class="inline-flex items-center gap-1.5 text-[var(--muted)] hover:text-[var(--accent)] transition-colors">
                      <span>GitHub Profile</span>
                      <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                        <path d="M4.5 11.5 11.5 4.5m0 0H5.75m5.75 0v5.75" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                      </svg>
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </li>

          <!-- Item 03 -->
          <li class="work-row hairline-b" data-preview="03">
            <button type="button"
                    class="work-trigger w-full py-7 md:py-10 text-left flex flex-col md:flex-row md:items-baseline justify-between gap-4 cursor-pointer"
                    aria-expanded="false"
                    aria-controls="work-panel-03"
                    data-cursor="View">
              <div class="flex items-baseline gap-4 md:gap-8">
                <span class="work-index font-mono text-xs md:text-sm text-[var(--muted)] transition-colors">03</span>
                <span class="work-title font-display text-3xl sm:text-5xl md:text-6xl tracking-tight text-[var(--ink)] transition-colors">
                  Interactive GitHub README
                </span>
              </div>
              <div class="flex items-center justify-between md:justify-end gap-6 pl-7 md:pl-0 font-mono text-xs text-[var(--muted)]">
                <span>GitHub Actions · Automation</span>
                <span class="text-[var(--ink)]">2026</span>
                <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                  <path d="M3 8h10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                  <path class="work-plus-v" d="M8 3v10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                </svg>
              </div>
            </button>

            <div id="work-panel-03" class="work-accordion" data-open="false">
              <div class="work-accordion-inner">
                <div class="pb-8 pl-7 md:pl-14 pr-4 grid grid-cols-1 md:grid-cols-12 gap-6">
                  <p class="md:col-span-8 text-base md:text-lg leading-relaxed text-[var(--muted)]">
                    A custom interactive developer profile driven by scheduled GitHub Actions workflows that automate profile state updates and repository highlights.
                  </p>
                  <div class="md:col-span-4 flex flex-col items-start md:items-end justify-end gap-3 font-mono text-xs">
                    <a href="https://github.com/Rafieaydin" target="_blank" rel="noopener noreferrer"
                       data-cursor="Open"
                       class="inline-flex items-center gap-1.5 text-[var(--ink)] hover:text-[var(--accent)] transition-colors">
                      <span>View on GitHub</span>
                      <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
                        <path d="M4.5 11.5 11.5 4.5m0 0H5.75m5.75 0v5.75" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
                      </svg>
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </li>
        </ol>
      </div>

      <!-- Floating Cursor-Follow Pure CSS/SVG Architectural Previews -->
      <div id="work-preview-layer" class="work-preview-layer" aria-hidden="true">
        <!-- Preview 01: Frappe HRMS Org Chart Schematic -->
        <div class="work-preview-card" data-preview-id="01">
          <div class="flex items-center justify-between font-mono text-[10px] uppercase tracking-wider text-[var(--muted)] pb-2 mb-3 hairline-b">
            <span>SPEC // 01</span>
            <span>FRAPPE DOCTYPE</span>
          </div>
          <svg viewBox="0 0 260 130" class="w-full h-auto" fill="none">
            <rect x="82" y="8" width="96" height="24" rx="2" stroke="currentColor" stroke-width="1.2"/>
            <text x="130" y="23" text-anchor="middle" fill="currentColor" font-family="Geist Mono, monospace" font-size="9">Employee</text>
            <path d="M130 32v18M55 50h150M55 50v18M130 50v18M205 50v18" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.2"/>
            <rect x="14" y="68" width="82" height="24" rx="2" stroke="currentColor" stroke-width="1.2"/>
            <text x="55" y="83" text-anchor="middle" fill="currentColor" font-family="Geist Mono, monospace" font-size="8.5">Department</text>
            <rect x="102" y="68" width="56" height="24" rx="2" stroke="#FF4A1C" stroke-width="1.4"/>
            <text x="130" y="83" text-anchor="middle" fill="#FF4A1C" font-family="Geist Mono, monospace" font-size="8.5">OrgChart</text>
            <rect x="166" y="68" width="80" height="24" rx="2" stroke="currentColor" stroke-width="1.2"/>
            <text x="206" y="83" text-anchor="middle" fill="currentColor" font-family="Geist Mono, monospace" font-size="8.5">MariaDB</text>
            <text x="14" y="118" fill="currentColor" fill-opacity="0.55" font-family="Geist Mono, monospace" font-size="8">PT POS INDONESIA · 2025</text>
          </svg>
        </div>

        <!-- Preview 02: Laravel REST Schema Schematic -->
        <div class="work-preview-card" data-preview-id="02">
          <div class="flex items-center justify-between font-mono text-[10px] uppercase tracking-wider text-[var(--muted)] pb-2 mb-3 hairline-b">
            <span>SPEC // 02</span>
            <span>LARAVEL REST</span>
          </div>
          <svg viewBox="0 0 260 130" class="w-full h-auto" fill="none">
            <rect x="8" y="12" width="244" height="26" rx="2" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/>
            <text x="18" y="29" fill="#FF4A1C" font-family="Geist Mono, monospace" font-size="9">GET</text>
            <text x="48" y="29" fill="currentColor" font-family="Geist Mono, monospace" font-size="9">/api/v1/jobs · 200 OK</text>
            <rect x="8" y="48" width="244" height="26" rx="2" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/>
            <text x="18" y="65" fill="#FF4A1C" font-family="Geist Mono, monospace" font-size="9">POST</text>
            <text x="52" y="65" fill="currentColor" font-family="Geist Mono, monospace" font-size="9">/api/v1/umkm/directory</text>
            <path d="M18 92h224" stroke="currentColor" stroke-opacity="0.2" stroke-width="1"/>
            <text x="18" y="114" fill="currentColor" fill-opacity="0.6" font-family="Geist Mono, monospace" font-size="8">CIMAHI PLATFORM · MYSQL · 2022</text>
          </svg>
        </div>

        <!-- Preview 03: GitHub Actions Pipeline Schematic -->
        <div class="work-preview-card" data-preview-id="03">
          <div class="flex items-center justify-between font-mono text-[10px] uppercase tracking-wider text-[var(--muted)] pb-2 mb-3 hairline-b">
            <span>SPEC // 03</span>
            <span>WORKFLOW DAG</span>
          </div>
          <svg viewBox="0 0 260 130" class="w-full h-auto" fill="none">
            <rect x="10" y="34" width="66" height="32" rx="2" stroke="currentColor" stroke-width="1.2"/>
            <text x="43" y="53" text-anchor="middle" fill="currentColor" font-family="Geist Mono, monospace" font-size="8.5">schedule</text>
            <path d="M76 50h22" stroke="#FF4A1C" stroke-width="1.4"/>
            <rect x="98" y="34" width="66" height="32" rx="2" stroke="#FF4A1C" stroke-width="1.4"/>
            <text x="131" y="53" text-anchor="middle" fill="#FF4A1C" font-family="Geist Mono, monospace" font-size="8.5">runner</text>
            <path d="M164 50h22" stroke="#FF4A1C" stroke-width="1.4"/>
            <rect x="186" y="34" width="64" height="32" rx="2" stroke="currentColor" stroke-width="1.2"/>
            <text x="218" y="53" text-anchor="middle" fill="currentColor" font-family="Geist Mono, monospace" font-size="8.5">README</text>
            <text x="10" y="110" fill="currentColor" fill-opacity="0.6" font-family="Geist Mono, monospace" font-size="8">GITHUB ACTIONS · 2026</text>
          </svg>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         5. ABOUT (Asymmetric Intro with Real DOM Word Reveal + Hairline Bento Grid)
         ====================================================================== -->
    <section id="about" aria-labelledby="about-heading" class="py-16 md:py-28 hairline-t" data-reveal-section>
      <div class="container-editorial">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 md:gap-12">
          <div class="md:col-span-4">
            <h2 id="about-heading" class="font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
              (About)
            </h2>
          </div>
          <div class="md:col-span-8">
            <p id="about-reveal" class="font-display text-3xl sm:text-4xl md:text-5xl leading-[1.12] tracking-tight text-[var(--ink)]">
              I am a Software Engineering graduate from Telkom University focused on backend architecture and practical full-stack systems. Most of my work lives in PHP, Laravel, Go, and SQL, alongside customizing Frappe Framework modules and connecting clean React or Vue interfaces. I care about readable codebases, clear data boundaries, and software that teams can maintain long after handoff.
            </p>
          </div>
        </div>

        <!-- Bento-Style Hairline Grid (varied spans, 1px borders, no drop shadows) -->
        <div class="mt-14 md:mt-20 grid grid-cols-1 md:grid-cols-12 hairline-t hairline-l">
          <!-- Stack Tile (7 cols) -->
          <div class="md:col-span-7 p-6 md:p-8 hairline-r hairline-b bg-[var(--bg)]">
            <div class="font-mono text-xs uppercase tracking-widest text-[var(--muted)] mb-6">
              Stack
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
              <div>
                <h3 class="font-mono text-xs text-[var(--ink)] mb-2.5">Backend</h3>
                <ul class="space-y-1 text-sm text-[var(--muted)]">
                  <li>PHP (main)</li>
                  <li>Go · Gin</li>
                  <li>Laravel</li>
                  <li>Frappe Framework</li>
                  <li>SQL · Redis</li>
                </ul>
              </div>
              <div>
                <h3 class="font-mono text-xs text-[var(--ink)] mb-2.5">Frontend</h3>
                <ul class="space-y-1 text-sm text-[var(--muted)]">
                  <li>JavaScript</li>
                  <li>ReactJS</li>
                  <li>VueJS</li>
                  <li>React Native</li>
                </ul>
              </div>
              <div>
                <h3 class="font-mono text-xs text-[var(--ink)] mb-2.5">Tools</h3>
                <ul class="space-y-1 text-sm text-[var(--muted)]">
                  <li>Linux (basic)</li>
                  <li>Git &amp; GitHub Actions</li>
                  <li>REST APIs</li>
                </ul>
              </div>
            </div>
          </div>

          <!-- Location Tile (5 cols) -->
          <div class="md:col-span-5 p-6 md:p-8 hairline-r hairline-b bg-[var(--surface)] flex flex-col justify-between gap-8">
            <div class="flex items-center justify-between font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
              <span>Location</span>
              <span>ID // W. JAVA</span>
            </div>
            <div>
              <p class="font-display text-3xl md:text-4xl text-[var(--ink)]">Depok, Indonesia</p>
              <p class="font-mono text-xs text-[var(--muted)] mt-2">-6.40, 106.82</p>
            </div>
          </div>

          <!-- Education Tile (7 cols) -->
          <div class="md:col-span-7 p-6 md:p-8 hairline-r hairline-b bg-[var(--surface)] flex flex-col justify-between gap-6">
            <div class="font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
              Education
            </div>
            <div class="flex flex-col sm:flex-row sm:items-baseline justify-between gap-2">
              <p class="font-display text-2xl md:text-3xl text-[var(--ink)]">
                Software Engineering, Telkom University
              </p>
              <span class="font-mono text-xs text-[var(--muted)]">2022–2026</span>
            </div>
          </div>

          <!-- Currently Tile (5 cols) — exact copy only -->
          <div class="md:col-span-5 p-6 md:p-8 hairline-r hairline-b bg-[var(--bg)] flex flex-col justify-between gap-6">
            <div class="flex items-center gap-2.5 font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
              <span class="status-dot" aria-hidden="true"></span>
              <span>Currently</span>
            </div>
            <p class="font-display text-2xl md:text-3xl text-[var(--ink)]">
              Open to backend &amp; full-stack roles
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         6. EXPERIENCE (Sticky Left Column + Scrolling Right Column)
         ====================================================================== -->
    <section id="experience" aria-labelledby="experience-heading" class="py-16 md:py-28 hairline-t" data-reveal-section>
      <div class="container-editorial grid grid-cols-1 md:grid-cols-12 gap-10 md:gap-12">
        <!-- Sticky Left -->
        <div class="md:col-span-4">
          <div class="md:sticky md:top-24">
            <p class="font-mono text-xs uppercase tracking-widest text-[var(--muted)] mb-3">
              (02) History
            </p>
            <h2 id="experience-heading" class="font-display text-5xl md:text-6xl tracking-tight text-[var(--ink)]">
              Experience
            </h2>
          </div>
        </div>

        <!-- Scrolling Right -->
        <div class="md:col-span-8 divide-y divide-[var(--border)] hairline-t hairline-b">
          <!-- Entry 1 -->
          <article class="py-8 md:py-10">
            <div class="font-mono text-xs text-[var(--muted)] mb-2">Oct 2025 – Mar 2026</div>
            <h3 class="font-display text-3xl md:text-4xl text-[var(--ink)]">Web Development Intern</h3>
            <p class="text-sm font-medium text-[var(--ink)] mt-1">
              PT Pos Indonesia <span class="text-[var(--muted)] font-normal">(Culture Management Division)</span>
            </p>
            <ul class="mt-4 space-y-2 text-sm md:text-base text-[var(--muted)] list-disc pl-5">
              <li>Customized Frappe HRMS modules covering Employee, Department, and Org Chart workflows for internal operations.</li>
              <li>Collaborated with the Culture Management Division in Agile Scrum sprints.</li>
              <li>Used the implemented HRMS work as the basis of an undergraduate thesis evaluating code quality under ISO/IEC 25010.</li>
            </ul>
          </article>

          <!-- Entry 2 -->
          <article class="py-8 md:py-10">
            <div class="font-mono text-xs text-[var(--muted)] mb-2">Jun – Aug 2025</div>
            <h3 class="font-display text-3xl md:text-4xl text-[var(--ink)]">Backend Developer Intern</h3>
            <p class="text-sm font-medium text-[var(--ink)] mt-1">Humic Centric Engineering</p>
            <ul class="mt-4 space-y-2 text-sm md:text-base text-[var(--muted)] list-disc pl-5">
              <li>Built Laravel backend functionality paired with a React frontend.</li>
              <li>Implemented server-side endpoints and database handling supporting case management services.</li>
            </ul>
          </article>

          <!-- Entry 3 -->
          <article class="py-8 md:py-10">
            <div class="font-mono text-xs text-[var(--muted)] mb-2">Jan – Jun 2022</div>
            <h3 class="font-display text-3xl md:text-4xl text-[var(--ink)]">Backend Developer</h3>
            <p class="text-sm font-medium text-[var(--ink)] mt-1">Sekolahan ID</p>
            <ul class="mt-4 space-y-2 text-sm md:text-base text-[var(--muted)] list-disc pl-5">
              <li>Built Laravel backend services for a job-seeker and UMKM platform in Cimahi.</li>
              <li>Developed REST APIs and MySQL schemas supporting local business listings and job workflows.</li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         7. CONTACT & FOOTER
         ====================================================================== -->
    <section id="contact" aria-labelledby="contact-heading" class="pt-16 pb-12 md:pt-28 md:pb-16 hairline-t" data-reveal-section>
      <div class="container-editorial">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <h2 id="contact-heading" class="font-mono text-xs uppercase tracking-widest text-[var(--muted)]">
            (Contact) Get in touch
          </h2>
          <a href="CV_ID.pdf" download
             data-magnetic
             data-cursor="CV"
             class="inline-flex items-center gap-2 font-mono text-xs uppercase tracking-wider px-3.5 py-2 hairline-all rounded-[2px] hover:border-[var(--accent)] hover:text-[var(--accent)] transition-colors">
            <span>Download CV</span>
            <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="M8 2.5v8.25m0 0L4.5 7.25M8 10.75l3.5-3.5M3 13.5h10" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
            </svg>
          </a>
        </div>

        <div class="py-6 md:py-10">
          <a href="mailto:rafie.aydin1@gmail.com"
             class="contact-email-link text-[var(--ink)]"
             data-cursor="Mail">
            rafie.aydin1@gmail.com
          </a>
        </div>
      </div>
    </section>
  </main>

  <footer class="hairline-t py-8">
    <div class="container-editorial flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 font-mono text-xs text-[var(--muted)]">
      <div class="flex flex-wrap items-center gap-6">
        <a href="https://github.com/Rafieaydin" target="_blank" rel="noopener noreferrer" data-cursor="Open" class="hover:text-[var(--accent)] transition-colors">GitHub</a>
        <a href="https://linkedin.com/in/rafieaydin" target="_blank" rel="noopener noreferrer" data-cursor="Open" class="hover:text-[var(--accent)] transition-colors">LinkedIn</a>
        <a href="CV_ID.pdf" download data-cursor="CV" class="hover:text-[var(--accent)] transition-colors">Download CV</a>
      </div>

      <div class="flex items-center gap-6">
        <a id="back-to-top" href="#top" data-magnetic data-cursor="Top" class="inline-flex items-center gap-1.5 text-[var(--ink)] hover:text-[var(--accent)] transition-colors">
          <span>Back to top</span>
          <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
            <path d="M8 13V3m0 0L4.5 6.5M8 3l3.5 3.5" stroke="currentColor" stroke-width="1.4" stroke-linecap="square"/>
          </svg>
        </a>
        <span>&copy; <span id="current-year">2026</span> Rafie Aydin Ihsan</span>
      </div>
    </div>
  </footer>
</body>
</html>
```

- [ ] **Step 2: Run automated HTML/CSS contract verification**

Run in PowerShell:
```powershell
node -e '
const fs = require("fs");
const html = fs.readFileSync("index.html", "utf8");
const checks = [
  ["canonical absolute", html.includes(`<link rel="canonical" href="https://rafieaydin.github.io/">`)],
  ["og:url absolute", html.includes(`<meta property="og:url" content="https://rafieaydin.github.io/">`)],
  ["og:image absolute", html.includes(`<meta property="og:image" content="https://rafieaydin.github.io/Assets/image/portfolio-share.jpeg">`)],
  ["hero line 1", html.includes("Rafie Aydin Ihsan")],
  ["hero line 2 aka Yuhnpa", html.includes("a.k.a.") && html.includes("Yuhnpa")],
  ["currently exact", html.includes("Open to backend &amp; full-stack roles")],
  ["no aria-label on about-reveal", !/<p[^>]*id="about-reveal"[^>]*aria-label/i.test(html)],
  ["CV links >= 2", (html.match(/href="CV_ID\.pdf"\s+download/g) || []).length >= 2],
  ["light palette tokens", html.includes("--bg: #FAFAFA") && html.includes("--ink: #111113") && html.includes("--accent: #FF4A1C")],
  ["dark palette tokens", html.includes("--bg: #0B0B0D") && html.includes("--ink: #F4F4F6")],
  ["required hooks", ["#theme-toggle","#theme-color-meta","#wib-clock","#work-preview-layer","#work-panel-01","#about-reveal","#custom-cursor","#back-to-top","#current-year"].every(id => html.includes(id.slice(1)))],
  ["no banned strings", !/(passionate|crafting digital experiences|turning ideas into reality|innovative solutions|Poppins|Roboto)/i.test(html)]
];
const failed = checks.filter(([, ok]) => !ok);
if (failed.length) { console.error("FAILED:", failed.map(f => f[0])); process.exit(1); }
console.log("HTML_CONTRACT_PASS", checks.length);
'
```
Expected: `HTML_CONTRACT_PASS 12`.

- [ ] **Step 3: Commit Task 2**

```bash
git add index.html
git commit -m "feat: build editorial portfolio markup and visual system"
```
Expected: Clean commit on `redesign`.

---

### Task 3: Implement Interactive JavaScript, Motion Choreography & Reduced-Motion Guards in `index.html`

**Files:**
- Modify: `index.html` (insert GSAP 3.12.5, ScrollTrigger 3.12.5, Lenis 1.1.14 CDN scripts + inline interaction IIFE before `</body>`)

**Interfaces:**
- Consumes DOM hooks from Task 2: `#theme-toggle`, `#theme-color-meta`, `#wib-clock`, `#work-preview-layer`, `.work-preview-card[data-preview-id]`, `.work-row[data-preview]`, `.work-trigger`, `.work-accordion`, `#about-reveal`, `[data-reveal-section]`, `.reveal-inner`, `[data-magnetic]`, `[data-cursor]`, `#custom-cursor`, `#custom-cursor-label`, `#back-to-top`, `#current-year`.
- Produces complete client-side runtime initializing:
  - `initThemeToggle()`
  - `initJakartaClock()`
  - `initCopyrightYear()`
  - `initAboutWordSplit()`
  - `initAccordions()`
  - `initCustomCursor()`
  - `initWorkPreview()`
  - `initMagnetic()`
  - `initScrollAndMotion()`

- [ ] **Step 1: Add CDN motion scripts and complete inline JS module before `</body>` in `index.html`**

Edit `index.html` immediately before `</body>` to add:

```html
  <!-- Motion Libraries (deferred; graceful fallback if offline/blocked) -->
  <script src="https://cdn.jsdelivr.net/npm/lenis@1.1.14/dist/lenis.min.js" defer></script>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js" defer></script>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js" defer></script>

  <script>
    window.addEventListener('DOMContentLoaded', function () {
      'use strict';

      var reducedMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      var finePointer = window.matchMedia && window.matchMedia('(hover: hover) and (pointer: fine)').matches;

      /* ------------------------------------------------------------------
         1. Theme Toggle (persists in localStorage + updates theme-color)
         ------------------------------------------------------------------ */
      function initThemeToggle() {
        var btn = document.getElementById('theme-toggle');
        var meta = document.getElementById('theme-color-meta');
        if (!btn) return;

        function syncState() {
          var isDark = document.documentElement.getAttribute('data-theme') === 'dark';
          btn.setAttribute('aria-pressed', isDark ? 'true' : 'false');
          if (meta) meta.setAttribute('content', isDark ? '#0B0B0D' : '#FAFAFA');
        }

        syncState();
        btn.addEventListener('click', function () {
          var currentlyDark = document.documentElement.getAttribute('data-theme') === 'dark';
          if (currentlyDark) {
            document.documentElement.removeAttribute('data-theme');
            try { localStorage.setItem('theme', 'light'); } catch (e) {}
          } else {
            document.documentElement.setAttribute('data-theme', 'dark');
            try { localStorage.setItem('theme', 'dark'); } catch (e) {}
          }
          syncState();
        });
      }

      /* ------------------------------------------------------------------
         2. Live Jakarta Clock (WIB, ticks every second)
         ------------------------------------------------------------------ */
      function initJakartaClock() {
        var el = document.getElementById('wib-clock');
        if (!el) return;

        var formatter = new Intl.DateTimeFormat('en-GB', {
          timeZone: 'Asia/Jakarta',
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
          hour12: false
        });

        function tick() {
          var now = new Date();
          var timeStr = formatter.format(now);
          el.textContent = timeStr + ' WIB';
          el.setAttribute('datetime', now.toISOString());
        }

        tick();
        setInterval(tick, 1000);
      }

      /* ------------------------------------------------------------------
         3. Dynamic Copyright Year
         ------------------------------------------------------------------ */
      function initCopyrightYear() {
        var el = document.getElementById('current-year');
        if (el) el.textContent = String(new Date().getFullYear());
      }

      /* ------------------------------------------------------------------
         4. About Paragraph: Real DOM Text Split into Word Spans
         ------------------------------------------------------------------ */
      function initAboutWordSplit() {
        var p = document.getElementById('about-reveal');
        if (!p || reducedMotion) return [];

        var raw = (p.textContent || '').replace(/\s+/g, ' ').trim();
        if (!raw) return [];

        var words = raw.split(' ');
        p.textContent = '';
        var spans = [];

        words.forEach(function (word, idx) {
          var span = document.createElement('span');
          span.className = 'about-word';
          span.textContent = word;
          p.appendChild(span);
          spans.push(span);
          if (idx < words.length - 1) {
            p.appendChild(document.createTextNode(' '));
          }
        });

        return spans;
      }

      /* ------------------------------------------------------------------
         5. Selected Work Accordions
         ------------------------------------------------------------------ */
      function initAccordions() {
        var triggers = document.querySelectorAll('.work-trigger');
        triggers.forEach(function (btn) {
          btn.addEventListener('click', function () {
            var expanded = btn.getAttribute('aria-expanded') === 'true';
            var panelId = btn.getAttribute('aria-controls');
            var panel = panelId ? document.getElementById(panelId) : null;
            var next = !expanded;

            btn.setAttribute('aria-expanded', next ? 'true' : 'false');
            if (panel) panel.setAttribute('data-open', next ? 'true' : 'false');

            if (typeof ScrollTrigger !== 'undefined') {
              setTimeout(function () { ScrollTrigger.refresh(); }, 450);
            }
          });
        });
      }

      /* ------------------------------------------------------------------
         6. Custom Cursor (fine pointer & no reduced motion)
         ------------------------------------------------------------------ */
      function initCustomCursor() {
        var cursor = document.getElementById('custom-cursor');
        var labelEl = document.getElementById('custom-cursor-label');
        if (!cursor || !labelEl || !finePointer || reducedMotion) return;

        var targetX = -100, targetY = -100;
        var currentX = -100, currentY = -100;
        var visible = false;

        document.addEventListener('pointermove', function (e) {
          targetX = e.clientX;
          targetY = e.clientY;
          if (!visible) {
            visible = true;
            cursor.style.opacity = '1';
          }
        }, { passive: true });

        document.addEventListener('pointerleave', function () {
          visible = false;
          cursor.style.opacity = '0';
        });

        function render() {
          currentX += (targetX - currentX) * 0.22;
          currentY += (targetY - currentY) * 0.22;
          cursor.style.transform = 'translate3d(' + (currentX - cursor.offsetWidth / 2) + 'px,' + (currentY - cursor.offsetHeight / 2) + 'px,0)';
          requestAnimationFrame(render);
        }
        requestAnimationFrame(render);

        var targets = document.querySelectorAll('[data-cursor]');
        targets.forEach(function (el) {
          el.addEventListener('pointerenter', function () {
            var text = el.getAttribute('data-cursor');
            if (!text) return;
            labelEl.textContent = text;
            labelEl.classList.remove('sr-only');
            cursor.classList.add('is-labeled');
          });
          el.addEventListener('pointerleave', function () {
            labelEl.textContent = '';
            labelEl.classList.add('sr-only');
            cursor.classList.remove('is-labeled');
          });
        });
      }

      /* ------------------------------------------------------------------
         7. Selected Work Cursor-Follow Preview Panel
         ------------------------------------------------------------------ */
      function initWorkPreview() {
        var layer = document.getElementById('work-preview-layer');
        if (!layer || !finePointer || reducedMotion) return;

        var cards = layer.querySelectorAll('.work-preview-card');
        var rows = document.querySelectorAll('.work-row[data-preview]');
        var activeId = null;
        var px = 0, py = 0, cx = 0, cy = 0;

        document.addEventListener('pointermove', function (e) {
          px = Math.min(e.clientX + 24, window.innerWidth - 330);
          py = Math.max(16, Math.min(e.clientY - 60, window.innerHeight - 180));
        }, { passive: true });

        function loop() {
          if (activeId) {
            cx += (px - cx) * 0.18;
            cy += (py - cy) * 0.18;
            layer.style.transform = 'translate3d(' + cx + 'px,' + cy + 'px,0) scale(1)';
          }
          requestAnimationFrame(loop);
        }
        requestAnimationFrame(loop);

        rows.forEach(function (row) {
          row.addEventListener('pointerenter', function (e) {
            activeId = row.getAttribute('data-preview');
            cx = Math.min(e.clientX + 24, window.innerWidth - 330);
            cy = Math.max(16, Math.min(e.clientY - 60, window.innerHeight - 180));
            cards.forEach(function (card) {
              card.classList.toggle('is-visible', card.getAttribute('data-preview-id') === activeId);
            });
            layer.classList.add('is-active');
          });

          row.addEventListener('pointerleave', function () {
            activeId = null;
            layer.classList.remove('is-active');
          });
        });
      }

      /* ------------------------------------------------------------------
         8. Subtle Magnetic Controls (fine pointer & no reduced motion)
         ------------------------------------------------------------------ */
      function initMagnetic() {
        if (!finePointer || reducedMotion) return;
        var items = document.querySelectorAll('[data-magnetic]');
        items.forEach(function (el) {
          el.addEventListener('pointermove', function (e) {
            var rect = el.getBoundingClientRect();
            var dx = ((e.clientX - rect.left) / rect.width - 0.5) * 8;
            var dy = ((e.clientY - rect.top) / rect.height - 0.5) * 6;
            el.style.transform = 'translate3d(' + dx.toFixed(1) + 'px,' + dy.toFixed(1) + 'px,0)';
          });
          el.addEventListener('pointerleave', function () {
            el.style.transform = 'translate3d(0,0,0)';
          });
        });
      }

      /* ------------------------------------------------------------------
         9. Lenis Smooth Scroll + GSAP / ScrollTrigger + IO Fallbacks
         ------------------------------------------------------------------ */
      function initScrollAndMotion(wordSpans) {
        if (reducedMotion) return;

        var lenis = null;
        if (typeof Lenis !== 'undefined') {
          lenis = new Lenis({
            duration: 1.05,
            easing: function (t) { return Math.min(1, 1.001 - Math.pow(2, -10 * t)); },
            smoothWheel: true
          });

          document.querySelectorAll('a[href^="#"]').forEach(function (anchor) {
            anchor.addEventListener('click', function (e) {
              var id = anchor.getAttribute('href');
              if (!id || id === '#') return;
              var target = document.querySelector(id);
              if (!target) return;
              e.preventDefault();
              lenis.scrollTo(target, { offset: -72 });
            });
          });
        }

        var hasGSAP = typeof gsap !== 'undefined' && typeof ScrollTrigger !== 'undefined';

        if (hasGSAP) {
          gsap.registerPlugin(ScrollTrigger);

          if (lenis) {
            lenis.on('scroll', ScrollTrigger.update);
            gsap.ticker.add(function (time) { lenis.raf(time * 1000); });
            gsap.ticker.lagSmoothing(0);
          }

          /* Hero Line Reveal */
          gsap.from('.reveal-inner', {
            yPercent: 105,
            opacity: 0,
            duration: 0.75,
            stagger: 0.1,
            ease: 'power3.out',
            clearProps: 'transform,opacity'
          });

          /* Section Entrances */
          gsap.utils.toArray('[data-reveal-section]').forEach(function (sec) {
            gsap.from(sec, {
              y: 24,
              opacity: 0,
              duration: 0.65,
              ease: 'power3.out',
              clearProps: 'transform,opacity',
              scrollTrigger: {
                trigger: sec,
                start: 'top 86%',
                once: true
              }
            });
          });

          /* About Word-by-Word Opacity Scrub */
          if (wordSpans && wordSpans.length) {
            gsap.to(wordSpans, {
              opacity: 1,
              stagger: 0.04,
              ease: 'none',
              scrollTrigger: {
                trigger: '#about-reveal',
                start: 'top 82%',
                end: 'bottom 48%',
                scrub: 0.5
              }
            });
          }
        } else {
          /* Native Fallback when GSAP CDN is unavailable */
          if (lenis) {
            function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
            requestAnimationFrame(raf);
          }
          if (wordSpans && wordSpans.length) {
            wordSpans.forEach(function (s) { s.style.opacity = '1'; });
          }
        }
      }

      /* Execute Runtime Modules */
      initThemeToggle();
      initJakartaClock();
      initCopyrightYear();
      var wordSpans = initAboutWordSplit();
      initAccordions();
      initCustomCursor();
      initWorkPreview();
      initMagnetic();
      initScrollAndMotion(wordSpans);
    });
  </script>
```

- [ ] **Step 2: Run automated JS syntax & guard verification**

Run in PowerShell:
```powershell
node -e '
const fs = require("fs");
const html = fs.readFileSync("index.html", "utf8");
const scripts = [...html.matchAll(/<script(?![^>]*src=)[^>]*>([\s\S]*?)<\/script>/gi)].map(m => m[1]);
if (scripts.length < 3) { console.error("Expected >=3 inline scripts (theme, tailwind, runtime), got", scripts.length); process.exit(1); }
scripts.forEach((code, i) => { new Function(code); });
const runtime = scripts[scripts.length - 1];
const requiredGuards = [
  "prefers-reduced-motion: reduce",
  "hover: hover",
  "pointer: fine",
  "Asia/Jakarta",
  "typeof Lenis",
  "typeof gsap",
  "typeof ScrollTrigger",
  "initThemeToggle",
  "initJakartaClock",
  "initAboutWordSplit",
  "initAccordions",
  "initCustomCursor",
  "initWorkPreview"
];
const missing = requiredGuards.filter(g => !runtime.includes(g));
if (missing.length) { console.error("Missing guards:", missing); process.exit(1); }
console.log("JS_SYNTAX_AND_GUARDS_PASS", scripts.length);
'
```
Expected: `JS_SYNTAX_AND_GUARDS_PASS 3`.

- [ ] **Step 3: Commit Task 3**

```bash
git add index.html
git commit -m "feat: add interactive motion, live WIB clock, and accessibility guards"
```
Expected: Clean commit on `redesign`.

---

### Task 4: Live Browser Verification, Editorial Audit & Final Polish

**Files:**
- Verify & optionally polish: `index.html`

- [ ] **Step 1: Serve locally and verify HTTP 200 on page, CV, and OG image**

Run in PowerShell:
```powershell
$p = Start-Process -FilePath python -ArgumentList "-m","http.server","8765" -PassThru -WindowStyle Hidden
Start-Sleep -Seconds 2
try {
  @("/", "/CV_ID.pdf", "/Assets/image/portfolio-share.jpeg") | ForEach-Object {
    $r = Invoke-WebRequest -Uri ("http://127.0.0.1:8765" + $_) -UseBasicParsing
    Write-Output "$_ -> $($r.StatusCode) ($($r.RawContentLength) bytes)"
  }
} finally {
  Stop-Process -Id $p.Id -Force
}
```
Expected: All three return `200`.

- [ ] **Step 2: Run live browser verification across viewports & states**

Start the local HTTP server (`python -m http.server 8765`) and use the browser tool/subagent (or Playwright/Chrome DevTools) to verify:
1. **Desktop (`1440×900`) — Light Mode:**
   - Top bar: left name, center `HH:MM:SS WIB` clock ticking live every second, right nav + `Download CV` (`CV_ID.pdf`) + theme toggle.
   - Hero: `Rafie Aydin Ihsan` / `a.k.a. Yuhnpa` (`Yuhnpa` italic in `#FF4A1C`), pulsing dot, human statement, scroll cue.
   - Marquee: smoothly scrolling serif stack with `#FF4A1C` asterisks; pauses on hover.
   - Selected Work: hover row `01`/`02`/`03` shows shift + accent + SVG diagram preview following cursor; clicking/pressing `Enter` expands accordion with `aria-expanded="true"`.
   - About: `#about-reveal` spans brighten from `0.2` to `1.0` on scroll; 4 hairline bento tiles (`Stack`, `Location`, `Education`, `Currently: Open to backend & full-stack roles`).
   - Experience: sticky left heading + scrolling right entries, zero invented metrics.
   - Contact & Footer: full-width `rafie.aydin1@gmail.com` underline animates on hover, `Download CV`, `GitHub`, `LinkedIn`, `Back to top`, dynamic `© YYYY`.
2. **Dark Mode:** Click `#theme-toggle`, confirm `#0B0B0D` background, `#F4F4F6` ink, `#FF4A1C` accent, reload page, and confirm `data-theme="dark"` persists from `localStorage`.
3. **Mobile (`390×844`):** Confirm `document.documentElement.scrollWidth <= window.innerWidth` (zero horizontal overflow), clean hero wrapping, hamburger-free scrollable nav strip with `Download CV`, custom cursor and hover preview hidden.
4. **Reduced Motion (`prefers-reduced-motion: reduce`):** Confirm zero stuck `opacity: 0` elements, all About words at `opacity: 1`, marquee stopped, pulsing ring stopped.
5. **Diagnostics:** Zero browser console errors and zero failed local requests.

- [ ] **Step 3: Fix any defects found, re-run contract + live checks, and commit polish if modified**

If any layout, contrast, or overflow issue is found in Step 2, edit `index.html`, re-run the Task 2 contract check, Task 3 JS syntax check, and Step 2 browser check, then commit:

```bash
git add index.html
git commit -m "fix: polish editorial layout and responsive spacing"
```
(Skip commit if zero changes were needed.)

- [ ] **Step 4: Final repo state verification & prepare 3-part response**

```bash
git status
git log -n 5 --oneline
```
Expected: Clean working tree on branch `redesign` (aside from any intentionally untracked `.impeccable/` directory if ignored/untouched), ready to present the final response in the user's exact requested format:
1. 5 short bullets explaining the design decisions.
2. The complete `index.html` in one code block.
3. 3 optional next improvements.
