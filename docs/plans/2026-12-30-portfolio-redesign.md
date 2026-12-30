# Plan: Portfolio cards, borderless list, and project icons

Branch: `portfolio-redesign` (worktree `../antoniocalabrese.dev-portfolio-redesign`)

## Goals

1. Replace the hero-banner cards on `/portfolio/` with a two-tier layout:
   - **Featured (top):** 2-column grid of compact icon-led cards with title, subtle top-right pill badge, description, and tech chips.
   - **More (bottom):** 3-column borderless list (icon + title + description, no card chrome or chips) for secondary/older projects.
2. Replace the wide hero banner on `/<slug>/` project detail pages with a 60px icon beside the `<h1>` title.
3. Add 128×128 WebP icons for Glimpse, Waypoint, Cyclops, LockIn, and Reload, driven by front matter (`icon`) with `emoji` fallback for projects without a dedicated icon. Remove the unused `*-hero.webp` banners and `image` front-matter fields.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Icon provenance & sizing | Source icons from Play Store listings (Glimpse, Waypoint, Cyclops, LockIn) and GitHub README `assets/logo.png` (Reload), resized to 128×128 WebP (`magick -filter Lanczos -resize 128x128 -strip -quality 85`) in `static/images/projects/<slug>-icon.webp`. No other binary assets added | 2x Retina sharpness for the 60px detail icon and 3x for 40px/36px listing icons while keeping payload tiny. Data stays in Hugo front matter (`icon:`), never hardcoded in templates |
| Icon fallback & styling | Render `icon` `<img>` when set, else `emoji` inside a subtle `--glass-bg` rounded square; use `--img` modifier (`background: transparent; border-color: transparent`) when `icon` is present. Remove `project-card__title-emoji` | Go CLIs/tools without logos align cleanly with app icons without double borders on real icons or duplicate emojis next to titles |
| Image attributes | Set explicit `width`/`height` (`40` on featured cards, `36` on list rows, `60` on detail hero) and `decoding="async"` (`loading="lazy"` on bottom list). Omit `fetchpriority="high"` on the 60px detail icon | Prevents layout shift (CLS); the `<h1>` is the LCP element so priority hints on a small icon are unnecessary |
| Top-right card badge | Optional `badge` front matter, defaulting to the first tag (`Android`, `Golang`, etc.), rendered as a non-interactive `<span>` pill | Balances featured cards visually without showing revenue/metrics or introducing nested links |
| Clickable surface & analytics | Remove the separate "View project →" CTA from cards. Put the stretched `<a>` (`::after` inset 0 inside `position: relative` card/row) on the title in both `project-card.html` and `project-row.html`, keeping `gtag('event', 'project_click', ...)` on that link. Keep `gtag('event', 'project_action_click', ...)` unchanged on the detail page outbound CTA | Single accessible link per item (title provides the accessible name), keyboard focus ring via `:has(...:focus-visible)`, right-click/middle-click preserved, and existing analytics event names unchanged |
| Accessibility | `alt=""` on all decorative icon `<img>` tags and `aria-hidden="true"` on the icon wrapper (covering both image and emoji fallback) | The adjacent title already identifies the project, avoiding redundant screen-reader announcements |
| Responsive layout | Featured grid: 2 columns, 1 column at `≤768px` (keeps existing `first 4` cap unchanged). Borderless list: 3 columns, 2 at `≤1024px`, 1 at `≤600px`. Detail `.project-hero__heading`: horizontal flex (`align-items: center; gap: 1rem`) | Preserves the site's existing breakpoints and keeps the icon + `<h1>` compact across desktop and mobile |
| Unused hero banners & schema | Switch `partials/project-schema.html` to read `.Params.icon` (dropping `.Params.image`), remove `static/images/projects/*-hero.webp` and `image:` front-matter fields, update the stale hero comment in `partials/seo.html` and remove the dead 2.048:1 comment in `assets/scss/main.scss`, and update `AGENTS.md` front-matter docs | `seo.html` uses `og_image` (not `image`), so removing unused banners eliminates dead assets and dead code paths while keeping valid JSON-LD `"image"` URLs |

## Ordered commits

1. **Plan:** Add `docs/plans/2026-12-30-portfolio-redesign.md`.
2. **Project icons:** Add the five 128×128 WebP icons in `static/images/projects/` and set `icon:` in front matter for Glimpse, Waypoint, Cyclops, LockIn, and Reload.
3. **Portfolio & project layouts:** Update `partials/project-card.html`, add `partials/project-row.html`, update `portfolio/list.html`, `portfolio/project.html`, `partials/project-schema.html`, and `assets/scss/main.scss`.
4. **Cleanup & docs:** Remove unused `image:` front-matter fields, delete `static/images/projects/*-hero.webp`, update the stale comment in `partials/seo.html`, and document `icon` / `badge` in `AGENTS.md`.

## Verification

- Every commit builds cleanly with `hugo --gc --minify -d <scratch>` with no new warnings or errors compared to `main`.
- Rendered JSON-LD on `/portfolio/` (`ItemList`) and `/glimpse/` (`MobileApplication`) parses via `python3 -m json.tool` and uses the `icon` URL for `"image"`.
- No-icon fallback (`aqi`, `hoodwatch`, `mc-cli`, `ws1cli`) renders cleanly with emoji tiles and no broken images.
- `grep` confirms no remaining `-hero.webp` or `.Params.image` references after Commit 4.
- Visual and keyboard check on desktop and mobile viewports confirms 2-col featured cards, 3-col borderless list, detail-page icon header, and focus-visible rings.
