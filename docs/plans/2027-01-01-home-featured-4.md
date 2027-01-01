# Plan: Show all 4 featured projects on the home page

Branch: `home-featured-4` (worktree `../antoniocalabrese.dev-home-featured-4`)

## Goals

1. Show all 4 featured projects (`Glimpse: Photo Widgets`, `Waypoint: GPS Test`, `Cyclops for Mobicontrol`, and `Reload`) in the home page `🚀 Featured` strip instead of capping at 2.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Home featured cap | Change `range first 2 $featured` to `range first 4 $featured` in `layouts/index.html` | Matches `/portfolio/`'s 4-card featured cap (`AGENTS.md`: max 4 featured projects) in the existing 2×2 `.projects-featured-grid`, automatically syncing `/` with all featured projects ordered by `weight` |
| No CSS/SEO changes | Keep existing `.projects-featured-grid`, `partials/project-card.html`, and `partials/seo.html` unchanged | `.projects-featured-grid` is already a responsive 2-column grid (1-column at `≤768px`) designed for up to 4 cards; home JSON-LD is unaffected |

## Ordered commits

1. **Plan:** Add `docs/plans/2027-01-01-home-featured-4.md`.
2. **Show 4 featured projects on home:** Update `layouts/index.html` from `first 2` to `first 4`.

## Verification

- Both commits build cleanly with `hugo --gc --minify -d <scratch>` with no new warnings beyond the known pre-existing deprecations (`css.Sass`/`@import` and `.Site.LanguageCode`) and zero errors.
- Rendered `/index.html` contains all 4 featured project cards (`Glimpse: Photo Widgets`, `Waypoint: GPS Test`, `Cyclops for Mobicontrol`, `Reload`) with `project_click` analytics handlers, and home JSON-LD still parses cleanly via `python3 -m json.tool`.
- Visual check of `/` at desktop and mobile (`≤768px`) widths confirms the 2×2 grid on desktop and 1-column stack on mobile sit cleanly below the grounded memoji divider without overflow.
