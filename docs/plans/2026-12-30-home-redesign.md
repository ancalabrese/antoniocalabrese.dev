# Plan: Home page redesign and config link fixes

Branch: `home-redesign` (worktree `../antoniocalabrese.dev-home-redesign`, stacked on `memoji-logo` — depends on `memoji-logo` merging into `main` first; warning counts are compared against `memoji-logo`)

## Goals

1. Fix two broken/typo URLs in `hugo.toml` (`params.social_icons.instagram` pointing to a misspelled GitHub URL, and `params.social[0].url` missing an `a` in `ancalabrese`).
2. Remove the 50 JS floating particles and pulsing 3-color `<h1>` glow animation.
3. Fix `.hero-cta` undefined CSS custom properties and switch home social icons to muted monochrome (`currentColor`).
4. Modernize the home page (`/`) with a split desktop hero, grounded memoji with a one-shot spring peek-up on load, a compact clickable monospace activity line, and a 2-card **🚀 Featured** strip reusing `partials/project-card.html`.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| `hugo.toml` link fixes | Remove broken `params.social_icons.instagram` (`https://github.com/anclabrese`) and fix `params.social[0].url` (`anclabrese` → `ancalabrese`). Keep the optional `{{ with .instagram }}` blocks in `layouts/index.html` and `layouts/about/list.html` so a real Instagram URL can be added later without template changes | Fixes a broken/misleading outbound link on both `/` and `/about/` and fixes the GitHub typo in JSON-LD `sameAs` |
| Remove particles | Delete `#particles` from `layouts/_default/baseof.html`, `setupParticles`/`createParticles` from `assets/js/main.js`, and `.particles`, `.particle`, `@keyframes float` (confirmed unused elsewhere), plus `.particle { display: none }` inside `@media (prefers-reduced-motion: reduce)` from `assets/scss/main.scss`. Replace with static radial ambient gradients on `.hero` | Eliminates unnecessary JS/DOM churn and dated template noise while keeping subtle depth |
| Home social icons & `.hero-cta` fix | Switch home social SVGs to `currentColor` (`aria-hidden="true"`, muted `--text-secondary` `#888` which meets ≥4.5:1 WCAG AA contrast against both body gradient endpoints `--bg-primary` `#0a0a0a` and `--bg-secondary` `#1a1a2e`, hover `--primary-color`) and drop the `@media (max-height: 800px)` fixed-left hack. Keep `<linearGradient id="icon-gradient">` in `baseof.html` because `/about/` still references it. Fix `.hero-cta` to use `--bg-secondary` fill, `--text-primary` text, and cyan→purple gradient border (replacing undefined `--bg-color` / `--text-color`), with hover keeping `--text-primary` on `--bg-secondary` plus `transform: translateY(-2px)` and a subtle `--primary-color` box-shadow | Fixes broken CSS custom properties (including hover text colour), cleans up visual hierarchy, and eliminates viewport overlap hacks without breaking `/about/` |
| Hero layout, typography, mobile & memoji grounding | Replace `.hero { margin-top: -80px }` and the pulsing 3-color gradient `<h1>` (`@keyframes glow` removed) with crisp `--text-primary` `<h1>` (cyan→purple gradient on `<span class="hero-name">Antonio</span>` only) inside a new split 2-column `.hero-grid` (`align-items: end`) above a new `.home-building` wrapper (`border-top: 1px solid var(--glass-border); margin-top: 0`). `.hero-memoji` sits flush on top of `.home-building`'s divider. At `≤820px`, `.hero-grid` stacks single-column (text first, centered, `padding-bottom: 0`, then memoji seated on the same divider). Set explicit `width="751" height="1096"` and `fetchpriority="high"` (eager, no `loading="lazy"`) on the above-the-fold memoji `<img>` with `height: clamp(220px, 34vh, 310px); width: auto;` | Removes the dated glow pulse, grounds the flat-bottomed laptop portrait on the horizontal divider on desktop/mobile/scroll, prevents CLS, and prioritizes the LCP hero image |
| Memoji animation & hover | Remove `pointer-events: none` from `.hero-memoji` so hover fires, add `overflow: hidden` on `.hero-memoji` to clip the bottom peek-up edge, animate `.hero-memoji img` with `@keyframes memoji-peek` (`0.65s`, `animation-fill-mode: backwards`) sliding up 32px, and apply `transform: rotate(-1.5deg) scale(1.02)` (`transform-origin: bottom center`) on `.hero-memoji:hover img` | Adds a playful touch without distraction; `backwards` fill releases `transform` after the intro so `:hover` tilt works cleanly, and the global `prefers-reduced-motion` rule collapses the intro to instant |
| Interactive activity line | `<button type="button" id="hero-activity" title="Show another activity">` with `aria-hidden="true"` on the decorative `>` prompt and blinking cursor, server-rendering the first activity inside `<span class="hero-activity__text" aria-live="polite">` as progressive enhancement and reading `params.activities` via `data-activities='{{ . | jsonify }}'` to cycle on click. Blink keyframe uses `0%, 100% { opacity: 1 } 50% { opacity: 0 }` so under `prefers-reduced-motion` (1 iteration, 0.01ms) the cursor ends visible and static | Keeps data in `hugo.toml` (not hardcoded in JS), gives screen readers clean text without reading "greater than", works with JS disabled, and handles reduced motion cleanly |
| Compact "Featured" strip | Render `first 2` featured projects from `site.GetPage "/portfolio"` (`Glimpse: Photo Widgets`, weight 10; `Waypoint: GPS Test`, weight 20) using `partials/project-card.html` inside `.projects-featured-grid`, labelled `🚀 Featured` with an `All projects →` link | Matches `/portfolio/`'s section label for shipped apps, reuses `project-card.html` and `project_click` analytics with zero duplication |
| SEO & structured data | Leave `layouts/partials/seo.html` unchanged (fixing `params.social[0].url` automatically fixes `sameAs` in JSON-LD) | Keeps existing meta tags and JSON-LD valid |

## Ordered commits

1. **Plan:** Add `docs/plans/2026-12-30-home-redesign.md`.
2. **Config link fixes:** Remove broken `params.social_icons.instagram` and fix `params.social[0].url` in `hugo.toml`.
3. **Remove particles:** Delete `#particles` from `layouts/_default/baseof.html`, particle JS from `assets/js/main.js`, and particle/float rules (including `.particle` in `prefers-reduced-motion`) from `assets/scss/main.scss`.
4. **Fix `.hero-cta` & home social icons:** Fix undefined CSS variables in `.hero-cta`, switch home social icons in `layouts/index.html` to monochrome `currentColor`, and drop the `max-height: 800px` fixed-left hack in `assets/scss/main.scss`.
5. **Hero redesign & Featured strip:** Switch `layouts/index.html` to the new `.hero-grid` split hero (removing `@keyframes glow` and pulsing 3-color `<h1>`), grounded memoji (`width="751" height="1096" fetchpriority="high"`, eager) with `memoji-peek` and hover tilt, interactive `#hero-activity` button, and new `.home-building` wrapper (`border-top: 1px solid var(--glass-border)`) containing the 2-card `🚀 Featured` strip, with supporting JS in `assets/js/main.js` and styles in `assets/scss/main.scss`.

## Verification

- Every commit builds cleanly with `hugo --gc --minify -d <scratch>` with the same warning count as `memoji-logo` and zero errors.
- Rendered JSON-LD on `/` parses via `python3 -m json.tool` and contains `https://github.com/ancalabrese` in `sameAs`.
- `/about/` and `/portfolio/` build cleanly; `/about/` renders Email, GitHub, and LinkedIn icons without the broken Instagram link.
- `#particles` and `@keyframes float` are absent from the codebase and rendered output.
- `data-activities` in rendered `/index.html` decodes and parses as valid JSON (including emoji/ZWJ sequences), and `#hero-activity` renders the first activity in HTML without JS.
- `.home-building` renders `Glimpse: Photo Widgets` and `Waypoint: GPS Test` via `project-card` with `project_click` handlers, and the memoji `<img>` has explicit `width="751" height="1096"`.
- Confirm `--text-secondary` (`#888`) icon contrast against both body gradient endpoints (`--bg-primary` `#0a0a0a` and `--bg-secondary` `#1a1a2e`), and confirm `prefers-reduced-motion` leaves the cursor visible/static and memoji settled.
