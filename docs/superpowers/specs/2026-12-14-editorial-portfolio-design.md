# Editorial Engineer Portfolio — Design Specification

**Date:** 2026-12-14  
**Branch:** `redesign`  
**Subject:** Rafie Aydin Ihsan (`Yuhnpa`) — Backend & Full-Stack Software Engineer  
**Target URL:** `https://rafieaydin.github.io/`

---

## 1. Goal & Delivery Scope

Build a single-page, self-contained editorial portfolio in [index.html](../../../index.html) on the `redesign` branch that feels handcrafted by a human designer and art director rather than generated from a template.

### Deliverables
1. Updated [index.html](../../../index.html) (single-file architecture: HTML + Tailwind CSS Play CDN + custom CSS variables + inline SVG icons + vanilla JS with GSAP/ScrollTrigger and Lenis via CDN).
2. Final chat response formatted strictly as:
   - 5 short bullets explaining the design decisions.
   - The complete `index.html` inside one code block.
   - 3 optional next improvements.

### Asset Preservation & Cleanup Policy
- **Preserve:** All screenshots in `Assets/image/` (including `portfolio-share.jpeg`) and [CV_ID.pdf](../../../CV_ID.pdf) remain on disk.
- **Defer deletion:** No legacy files or directories are deleted until the user confirms the audited list in Section 6.

---

## 2. Visual System (Refined Monochrome + Single Accent)

The site refines the original monochrome palette (gallery white, zinc neutrals, obsidian ink) for high-contrast editorial clarity across light and dark themes, paired with exactly one accent color.

### Color Tokens (CSS Custom Properties)
- **Light Mode (default on `:root`):**
  - `--bg`: `#FAFAFA` (gallery white)
  - `--surface`: `#F2F2F4` (subtle neutral surface)
  - `--ink`: `#111113` (obsidian ink)
  - `--muted`: `#5C5C64` (WCAG AA secondary text)
  - `--border`: `rgba(17, 17, 19, 0.14)` (`1px` hairline dividers)
- **Dark Mode (`[data-theme="dark"]`):**
  - `--bg`: `#0B0B0D` (ink-black ground)
  - `--surface`: `#141417` (elevated dark surface)
  - `--ink`: `#F4F4F6` (paper-tinted ink)
  - `--muted`: `#92929C` (WCAG AA secondary text)
  - `--border`: `rgba(244, 244, 246, 0.14)` (`1px` hairline dividers)
- **Single Accent (invariant across themes):**
  - `--accent`: `#FF4A1C` (vivid orange-red)
  - `--accent-ink`: `#FFFFFF` (for high-contrast selection/badge text)
  - **Allowed uses of `--accent`:** pulsing availability dot, the italic hero emphasis word `Yuhnpa`, marquee separator asterisks, interactive hover/focus states, custom cursor pill/text, and `::selection`. Nowhere else.

### Theme Initialization & Persistence
- A small blocking `<script>` in `<head>` reads `localStorage.getItem('theme')`, falls back to `window.matchMedia('(prefers-color-scheme: dark)')`, applies `data-theme="dark"` on `<html>` before first paint to prevent flash, and updates `<meta name="theme-color">` (`#FAFAFA` for light, `#0B0B0D` for dark).
- Toggling the theme updates `data-theme`, `localStorage`, `<meta name="theme-color">`, and button `aria-pressed` state.

### Surface, Geometry & Texture
- **Film-grain overlay:** Fixed full-viewport inline SVG `<feTurbulence>` noise layer at `~3.5%` opacity (`pointer-events: none`, `z-index` above background without blocking interaction).
- **Corners & dividers:** Square or max `4px` border radius (`--radius: 4px` max). `1px` hairline borders replace shadowed cards throughout.

### Hard Bans
- No purple/blue/pink gradients, no gradient text, no glassmorphism, no glowing blobs, no neon-on-navy.
- No Inter, Roboto, or Poppins fonts.
- No emoji used as UI icons (inline SVGs only).
- No `"Hi, I'm ___"` hero, no centered-everything layout, no grid of identical rounded cards with drop shadows.
- No generic filler copy (`"passionate"`, `"crafting digital experiences"`, `"turning ideas into reality"`, `"innovative solutions"`).
- No lorem ipsum, no stock photos, and **no invented metrics anywhere**.

---

## 3. Typography & Spacing Scale

- **Google Fonts:**
  - Display: `"Instrument Serif"` (weights `400` normal and italic) — `--font-display`
  - Body: `"Geist"` (weights `400`, `500`) — `--font-sans`
  - Metadata / Technical: `"Geist Mono"` (weights `400`, `500`) — `--font-mono`
- **Hero Display Scale:**
  - `font-size: clamp(3.5rem, 12vw, 11rem)`
  - `letter-spacing: -0.04em`
  - `line-height: 0.9`
  - Must wrap cleanly on mobile viewports (`390px`) without horizontal overflow.
- **Spacing & Layout Tokens:**
  - Consistent CSS custom properties for container width, horizontal gutters (`--gutter`), section rhythm (`--section-space`), and easing (`--ease-editorial: cubic-bezier(0.16, 1, 0.3, 1)`).

---

## 4. Layout & Section Specifications

### 4.1 Top Bar (`<header>`)
- **Structure:** Sticky, full-width bar with solid `--bg` background and a `1px` bottom hairline border (`--border`). Not a floating pill.
- **Desktop alignment (3 zones):**
  - **Left:** `Rafie Aydin — Software Engineer` (home anchor).
  - **Center:** Live Jakarta clock in `Geist Mono` (`tabular-nums`), formatted `HH:MM:SS WIB` using `Intl.DateTimeFormat('en-GB', { timeZone: 'Asia/Jakarta', hour12: false, ... })`, updating every second.
  - **Right:** Navigation links (`Work`, `About`, `Experience`, `Contact`), `Download CV` link (`href="CV_ID.pdf" download`), and theme toggle button (inline SVG sun/moon icon, `aria-label="Toggle color theme"`, `aria-pressed`).
- **Mobile layout:** Hamburger-free layout. Brand + clock + theme toggle on top row, with a clean horizontally scrollable nav strip (including `Download CV`) directly below or cleanly wrapped with zero clipping.

### 4.2 Hero (`<section>`)
- **Headline (`<h1>`):** Massive two-line composition in `Instrument Serif`:
  - Line 1: `Rafie Aydin Ihsan`
  - Line 2: `a.k.a. ` followed by `<em class="italic text-[var(--accent)]">Yuhnpa</em>`
- **Status Mono Line:**
  - Pulsing `8px` `--accent` dot (static under `prefers-reduced-motion: reduce`) + `Backend & Full-Stack Engineer — Depok, ID — Available for work`.
- **Positioning Statement:**
  - Asymmetric right-offset column containing a single direct sentence in a human voice about building reliable backend systems, APIs, and internal enterprise applications.
- **Bottom Baseline:**
  - Left: mono coordinates `-6.40° S, 106.82° E`.
  - Right: subtle scroll cue (`Scroll to explore` + inline SVG down arrow) linking to `#work`.

### 4.3 Stack Marquee
- Full-width horizontal band bounded by top and bottom `1px` hairlines.
- Infinite smooth horizontal track in large `Instrument Serif`:
  `PHP * Go * Laravel * Gin * Frappe * React * Vue * Redis * SQL * Linux`
- Separators are small `--accent` asterisks (`*`).
- Pauses smoothly on hover and `:focus-within`; stops animation cleanly under `prefers-reduced-motion: reduce`.

### 4.4 Selected Work (`#work`)
- **Format:** Numbered editorial list (`01`, `02`, `03`) separated by full-width `1px` hairline dividers. Zero cards or shadows.
- **Row Anatomy:**
  - Left: mono index (`01`) + large `Instrument Serif` project title.
  - Right: mono stack tags + year + subtle `+`/`−` indicator.
- **Hover Behavior (pointer devices, disabled on touch & reduced motion):**
  - Row text shifts slightly right, index/title highlights in `--accent`, and a fixed/floating preview panel follows the cursor displaying a **pure CSS + inline SVG architectural diagram** tailored to the project (no external or `<img>` screenshots):
    - `01`: Stylized Org Chart / Frappe DocType hierarchy schematic.
    - `02`: Stylized REST API endpoint & relational schema schematic (`GET /jobs`, `POST /umkm`).
    - `03`: Stylized GitHub Actions workflow DAG & scheduled build badge schematic.
- **Click / Keyboard Accordion Behavior:**
  - Each row button uses `aria-expanded` and `aria-controls` targeting an inline accordion panel (`grid-template-rows: 0fr -> 1fr` transition, `400ms–600ms` editorial ease), calling `ScrollTrigger.refresh()` after height transitions settle.
- **Entries:**
  - **01 — HRMS Customization (Frappe)** (`Frappe · Python · MariaDB`, `2025`): Extended open-source Frappe HRMS with Employee, Department, and Org Chart modules at PT Pos Indonesia.
  - **02 — Sekolahan ID** (`Laravel · PHP · MySQL · REST`, `2022`): Built backend services for a job-seeker and UMKM platform in Cimahi. Links: `http://umkmcimahi.com/` (Live Platform) and `https://github.com/Rafieaydin` (GitHub).
  - **03 — Interactive GitHub README** (`GitHub Actions · Automation`, `2026`): Custom automated developer profile driven by scheduled GitHub Actions workflows. Link: `https://github.com/Rafieaydin` (View on GitHub).

### 4.5 About (`#about`)
- **Top Asymmetric Grid:**
  - Left column: small mono label `(About)`.
  - Right column: 3–4 sentence factual paragraph describing Rafie's focus on backend architecture, enterprise HR tooling, and full-stack delivery from Depok, Indonesia.
  - **Word-by-word reveal implementation:** Keep the real text directly in the DOM inside the `<p>` element, split into per-word `<span>` wrappers (separated by real whitespace) for scroll-scrubbed opacity reveal (`0.18` → `1.0`). **Do NOT put `aria-label` on the `<p>` element** so assistive technologies read the real DOM text naturally.
- **Bento-Style Hairline Grid (varied spans, `1px` borders, no drop shadows):**
  1. **Stack** (wide tile, grouped clearly):
     - `Backend`: `PHP`, `Go`, `Laravel`, `Gin`, `Frappe Framework`, `SQL`, `Redis`
     - `Frontend`: `JavaScript`, `ReactJS`, `VueJS`, `React Native`
     - `Tools`: `Linux (basic)`, `Git`, `REST APIs`
  2. **Location:** `Depok, Indonesia` + mono coordinates `-6.40, 106.82`
  3. **Education:** `Software Engineering, Telkom University, 2022–2026`
  4. **Currently:** `Open to backend & full-stack roles` (strictly this statement only; no claims about current projects or ongoing builds).

### 4.6 Experience (`#experience`)
- **Layout:** Two-column asymmetric layout on desktop — sticky left column (`position: sticky`) holding the `(Experience)` label and section heading, paired with a scrolling right column of chronological entries separated by hairlines. Stacks cleanly on mobile.
- **Entry Structure:** Mono date range, large `Instrument Serif` role title, company/division line, and 2–3 concise factual bullets (zero invented metrics):
  1. **Web Development Intern** — `PT Pos Indonesia (Culture Management Division)` · `Oct 2025 – Mar 2026`
     - Customized open-source Frappe HRMS Employee, Department, and Org Chart modules for internal operations.
     - Collaborated in Agile Scrum sprints within the Culture Management Division.
     - Used the implemented HRMS work as the subject of an undergraduate thesis evaluating code quality under ISO/IEC 25010.
  2. **Backend Developer Intern** — `Humic Centric Engineering` · `Jun – Aug 2025`
     - Built Laravel backend functionality paired with a React frontend.
     - Developed server-side data handling and endpoints supporting case management workflows.
  3. **Backend Developer** — `Sekolahan ID` · `Jan – Jun 2022`
     - Built Laravel backend services for a job-seeker and UMKM platform in Cimahi.
     - Implemented RESTful endpoints and MySQL database structures for local business and employment workflows.

### 4.7 Contact & Footer (`#contact` / `<footer>`)
- **Primary Call to Action:**
  - Small mono prompt (`(Contact)` / `Start a conversation`).
  - Giant full-width clickable email link `rafie.aydin1@gmail.com` (`mailto:rafie.aydin1@gmail.com`) set in fluid oversized `Instrument Serif` (`clamp(...)` scaled to fit comfortably without horizontal overflow). Animated `--accent` underline on hover + custom cursor turns accent (`Mail`).
- **Secondary Footer Row (hairline top border):**
  - Links: `GitHub` (`https://github.com/Rafieaydin`), `LinkedIn` (`https://linkedin.com/in/rafieaydin`), `Download CV` (`href="CV_ID.pdf" download`), and `Back to top` button/anchor.
  - Copyright: `© <YYYY> Rafie Aydin Ihsan` populated dynamically via JavaScript (`new Date().getFullYear()`).

---

## 5. Interaction, Motion, Accessibility & SEO

### 5.1 Motion System
- **Libraries:** GSAP 3 + ScrollTrigger + Lenis loaded via CDN (`defer`), wrapped in defensive `typeof gsap !== 'undefined'` / `typeof Lenis !== 'undefined'` checks with native scroll + `IntersectionObserver` fallbacks.
- **Easing & Timing:** `cubic-bezier(0.16, 1, 0.3, 1)` (`power3.out` / `expo.out` equivalents in GSAP), durations between `400ms` and `800ms`. No bouncy or spring-overshoot curves.
- **Choreography:**
  - **Custom Cursor:** Small `8px` dot following pointer via `requestAnimationFrame` lerp; expands into a pill badge showing context words (`View`, `Open`, `Mail`, `Top`) over interactive elements. Automatically hidden and disabled on coarse-pointer / touch devices (`(pointer: fine)` check).
  - **Hero Reveal:** Line-by-line `translateY(100%)` → `0` inside `overflow: hidden` clip masks on initial load.
  - **Magnetic Controls:** Subtle `±6px` translate pull on primary actions (`Download CV`, theme toggle, `Back to top`) on fine pointers.
  - **Smooth Scroll:** Lenis synced with GSAP ticker and `ScrollTrigger.update`, intercepting `#anchor` clicks cleanly.
  - **Section Entrances & Word Scrub:** Fade + subtle `translateY` (`24px` → `0`) on section entrances; About paragraph words scrubbed from `0.18` to `1` opacity as the block traverses the viewport.
- **Reduced Motion (`prefers-reduced-motion: reduce`):**
  - Disables Lenis, GSAP animations, marquee translation, custom cursor, floating project preview, pulsing availability dot, and magnetic transforms. All sections and About text render immediately at full `opacity: 1`.

### 5.2 Accessibility & Semantics
- Landmarks: `<header>`, `<nav aria-label="...">`, `<main id="main">`, `<section aria-labelledby="...">`, `<footer>`.
- Skip-to-content link visible on `:focus`.
- Visible `2px solid var(--accent)` `:focus-visible` outlines with `3px` offset.
- WCAG AA contrast verified for `--ink` and `--muted` on both `--bg` and `--surface` in light and dark modes.
- All buttons/icon controls have explicit `type="button"` and `aria-label` where needed; all icons are inline `<svg aria-hidden="true">`.

### 5.3 SEO & Metadata
- `<title>`: `Rafie Aydin Ihsan (Yuhnpa) — Backend & Full-Stack Software Engineer`
- `<meta name="description">`: concise, factual summary (backend/full-stack engineer, Telkom University graduate, Depok, Indonesia).
- `<link rel="canonical" href="https://rafieaydin.github.io/">`
- Open Graph & Twitter tags with **absolute URLs on `https://rafieaydin.github.io/`**:
  - `og:type`: `website`
  - `og:url`: `https://rafieaydin.github.io/`
  - `og:title` & `og:description`
  - `og:image`: `https://rafieaydin.github.io/Assets/image/portfolio-share.jpeg` (verified present on disk at `Assets/image/portfolio-share.jpeg`)
  - `twitter:card`: `summary_large_image`
- Inline SVG data-URI favicon (`AYN` / geometric mark matching monochrome + `#FF4A1C`).
- **Deployment note:** Both `Assets/image/portfolio-share.jpeg` and `CV_ID.pdf` currently exist on disk as untracked files in git; they must be staged and committed before pushing/deploying the `redesign` branch so live `https://rafieaydin.github.io/` resolves both URLs without 404s.

---

## 6. Legacy Asset Audit & Cleanup Plan (Gated on User Confirmation)

An audit of the repository (`git grep` + workspace scan) found the following references to legacy paths:

### Exact Reference Audit
- **`index.html` (current legacy file being replaced):**
  - Line 27: `./Assets/lib/fontawesome-free/css/all.min.css`
  - Line 28: `./Assets/css/index.css`
  - Lines 161–165: `./Assets/js/intro.js`, `./Assets/js/data/timeline.js`, `./Assets/js/data/project.js`, `./Assets/js/timeline.js`, `./Assets/js/project.js`
  - Line 168: `./Assets/moments/moments.js`
- **`Assets/css/index.css`:**
  - Lines 3 & 11: `../fonts/red-hat-display.woff2` and `../fonts/red-hat-text.woff2`
- **`Assets/moments/moments.js`:**
  - JSDoc comments (lines 7 & 26) referencing `assets/moments/moments.js` and `assets/moments/lib.js`
- **`package.json` & `package-lock.json`:**
  - Only declare `"aos": "^3.0.0-beta.6"`, which is not referenced anywhere in `index.html` or active scripts.
- **`node_modules/`:**
  - Local npm install artifacts for `aos` (`node_modules/classlist-polyfill/CHANGELOG.md` mentions `package.json` in changelog text).

### Special File Identification
- **`Assets/moments/`:** A modular scroll-animation helper directory from an earlier design iteration (`moments.js` loader + `lib.js` viewport helper + `picture-develops/` and `word-highlight/` CSS/JS modules), dynamically imported on line 168 of the legacy `index.html`.
- **`Assets/c`:** A `0`-byte empty file committed in `7c2c746` (`first commit`), unreferenced anywhere in the codebase (almost certainly an accidental shell artifact).

### Cleanup Action (Requires Explicit Confirmation Before Execution)
Once the user confirms, implementation will:
- **Keep:** `Assets/image/` (all screenshots including `portfolio-share.jpeg`), `Assets/image2.jpeg`, `Assets/image3.jpeg`, `Assets/logo2.jpeg`, and `CV_ID.pdf`.
- **Delete (pending confirmation):** `Assets/css/`, `Assets/js/`, `Assets/lib/`, `Assets/fonts/`, `Assets/moments/`, `Assets/c`, `package.json`, `package-lock.json`, and `node_modules/` (plus check if `.impeccable/` scratch artifacts should remain untracked or be ignored/removed).

---

## 7. Verification Criteria (For Implementation Phase)

When [index.html](../../../index.html) is built, verify over a local HTTP server:
1. **Desktop (`1440×900`) & Mobile (`390×844`)** visual & layout checks in **light mode**, **dark mode**, and **`prefers-reduced-motion: reduce`**.
2. **Zero console errors**, zero broken asset/font requests, and zero horizontal overflow (`scrollWidth <= innerWidth`) on mobile and desktop.
3. **Interactive checks:** live `WIB` clock ticking every second, theme toggle + `localStorage` persistence + `theme-color` meta sync, marquee pause on hover, Selected Work cursor-follow diagram on desktop + accordion keyboard/click expand on all viewports, About word-opacity scroll reveal with real DOM text, `Download CV` pointing to `CV_ID.pdf`, dynamic footer copyright year, and visible accent `:focus-visible` rings.
4. **Metadata check:** `<link rel="canonical">`, `og:url`, and `og:image` all resolve to `https://rafieaydin.github.io/...`, with `Assets/image/portfolio-share.jpeg` and `CV_ID.pdf` verified on disk.
