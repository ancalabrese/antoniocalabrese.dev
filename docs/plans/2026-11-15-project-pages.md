# Plan: AGENTS.md and per-project pages

Branch: `project-pages` (worktree `../antoniocalabrese.dev-project-pages`)

## Goals

1. Replace the stale `CLAUDE.md` with a tool-neutral `AGENTS.md` that also records the
   plan → commit → agent-review workflow, so it does not have to be repeated each session.
2. Give every project its own indexable page at `/<slug>/`. Clicking a card on
   `/portfolio/` goes there.
3. Make `/<slug>/` a home for project-specific pages (e.g. `/<slug>/privacy-policy/` for
   the Play Store), without building any of those pages yet.

## Current state

- Projects are a `[[params.projects]]` array in `hugo.toml`. Cards link straight out to
  Play or GitHub (`partials/project-card.html`). The `/portfolio/` ItemList JSON-LD is
  built from the same array.
- `layouts/portfolio/single.html` and `layouts/projects/single.html` are unused theme
  leftovers with hardcoded colours.
- Breadcrumb JSON-LD in `partials/seo.html` assumes every page is one level under Home.
- `CLAUDE.md` describes an in-progress migration and a theme submodule. Neither is true
  any more.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Where project data lives | One branch bundle per project: `content/portfolio/<slug>/_index.md`. Front matter holds the card fields; the body holds the long description | Real pages are what make it indexable. A branch bundle can own child pages (privacy policy) and page resources. One file per project beats one big TOML array |
| How `/portfolio/<slug>/` becomes `/<slug>/` | `[permalinks.section] portfolio = "/:slugorcontentbasename/"` and `[permalinks.page] portfolio = "/:sections[1:]/:slugorcontentbasename/"` | Verified on Hugo 0.168: the portfolio list stays at `/portfolio/`, `glimpse/_index.md` → `/glimpse/`, `glimpse/privacy-policy.md` → `/glimpse/privacy-policy/`. Keeps every project in one section instead of a top-level directory per project, with no per-file `url:` overrides to keep in sync |
| Template for project pages | Keep `layouts/portfolio/list.html` for `/portfolio/`. Add `layouts/portfolio/project.html`, selected by a `cascade` in `content/portfolio/_index.md` that targets `kind: section, path: "/portfolio/*"` | `/portfolio/` and the bundles are all kind `section`. A `section.html` would also take over the listing on Hugo ≥0.146, which was verified. The path target keeps the cascade off the `_index.md` that declares it |
| Slug collisions | The portfolio list template calls `errorf` if a slug matches a top-level section, a top-level `static/` entry (read with `os.ReadDir`), or a generated root file | A collision would silently overwrite a page or write into `static/images/`. Failing the build is cheap insurance |
| Card click target | The whole card links to `/<slug>/`. The Play/GitHub button moves to the project page | This is what the request asks for, and it funnels search and card traffic through the indexable page. One link per card keeps the existing stretched-link pattern (no nested links) |
| Card CTA label | "View project" with a right arrow (internal), replacing `action_label` on the card | The old label ("Download on Play") would now be misleading on the card |
| Analytics | The card keeps `project_click`, with `url` set to the internal page. The outbound button on the project page fires `project_action_click` with `action_url` | Clicks on the card and the outbound conversion are different funnel steps. Reusing one name would merge them |
| Ordering | `weight` front matter, lowest first, matching today's array order | Preserves current order. Hugo's default page ordering is weight-based |
| Slugs | `glimpse`, `waypoint`, `lockin`, `cyclops`, `reload`, `mc-cli`, `ws1cli`, `hoodwatch`, `aqi` | Short and brand-like. They become permanent public URLs (Play privacy links will point here) |
| Long-form copy | Migrate the existing `long_description`. Where it is empty, the page shows the short description only | Writing new marketing copy is the owner's call. It is flagged as a follow-up, not invented |
| Structured data on a project page | `MobileApplication` (Play apps; `applicationCategory` from front matter) or `SoftwareSourceCode` (GitHub tools), with `url` = the page and the store/repo link as `installUrl`/`codeRepository`. No `aggregateRating` | Same split the portfolio ItemList already uses. Ratings must be visible on the page to be allowed in markup, so the apps are knowingly ineligible for star rich results |
| Share image | Optional `og_image` front matter; otherwise the site default | The hero WebPs don't preview on LinkedIn, and some are small or transparent |
| Project sub-pages | A `portfolio/single.html` layout for plain prose pages (privacy policy etc.), plus an archetype. No real sub-pages are created now | The request says "in the future". The mechanism should exist and be documented, but no legal text gets invented |

## Commits

Each commit builds on its own and gets an agent review until LGTM (see `AGENTS.md`).

1. **Add AGENTS.md and project-pages plan.** Create `AGENTS.md`. Reduce `CLAUDE.md` to
   `@AGENTS.md` so Claude Code still loads it. Add this plan.
   *Verify:* the content matches the repo (no submodule; Cloudflare Pages; React on the
   `react` branch).
2. **Move projects into content bundles with pages at `/<slug>/`.**
   - Create `content/portfolio/<slug>/_index.md` × 9 from `[[params.projects]]`, then
     delete the array.
   - Add the `[permalinks]` config.
   - `layouts/portfolio/list.html`: range over `.Sections`, keep the featured/more split,
     and add the collision guard.
   - `partials/project-card.html`: take a page, and link to `.RelPermalink`.
   - New project page template (`layouts/portfolio/project.html`, selected by the cascade
     in `content/portfolio/_index.md`): hero image or emoji, title, lead, chips, outbound CTA, Markdown body,
     links to child pages, and a back link. Styles go in `main.scss` using the CSS
     variables.
   - `partials/seo.html` portfolio ItemList: read from the pages, with each item `url` set
     to the project page.
   - Delete the dead `layouts/portfolio/single.html` and `layouts/projects/single.html`.
   - `AGENTS.md`: add the "Projects" section (bundles, slugs, collision guard, ordering) and the `content/portfolio/<slug>/` row. Remove projects from the `hugo.toml` row.

   *Verify:* `hugo --gc --minify` adds no new warnings. `public/<slug>/index.html` exists
   for all 9. Card hrefs point at `/<slug>/`. The JSON-LD parses. `/portfolio/` order and
   featured split are unchanged.
3. **Structured data and meta for project pages.** In `seo.html`:
   - A `MobileApplication` / `SoftwareSourceCode` block for project pages.
   - `og:image` from an optional `og_image` field, falling back to the site default.
   - Breadcrumbs built from the page's real ancestors: Home › Projects › Name, and one
     level deeper for sub-pages.

   *Verify:* every JSON-LD block on `/`, `/about/`, `/blog/`, `/portfolio/` and each
   `/<slug>/` parses with `json.tool`. Breadcrumb positions and items are correct.
4. **Scaffolding for project sub-pages.**
   - `layouts/portfolio/single.html` (prose page) and `archetypes/project-page.md`.
   - JSON-LD `WebPage` for sub-pages.
   - Document `hugo new content/portfolio/<slug>/privacy-policy.md --kind project-page`
     in `AGENTS.md`.

   *Verify:* with a throwaway draft sub-page and `hugo -D`, it renders at
   `/<slug>/privacy-policy/` with correct breadcrumbs, and it is listed on the project
   page. Then delete the draft.

5. **Make the Glimpse hero image fill its frame** (owner feedback after commit 4). The
   file had transparent ~80px rounded corners baked in, and the rest was 76–100% opaque.
   That left dark wedges inside the 20px rounded frame on the project page and the card.
   Rebuild each corner by extrapolating the background:
   - fit a quadratic surface per channel to the nearby background pixels, leaving out the
     white artwork and refitting to drop outliers;
   - blend the fit in, feathered over about 18px across the old arc;
   - flatten onto `--bg-primary` (`#0a0a0a`), the colour the image already showed through
     to, so the result is opaque and looks unchanged elsewhere.

   Mirroring adjacent patches was tried first and rejected: the gradient is diagonal, so
   it left visible arcs. This is an asset fix; no CSS changes.

   *Verify:* the image is opaque (`srgb`, no alpha) and 1024×500. A 3×-scaled,
   contrast-stretched (2%×2%) crop of each 160px corner shows no arc. Pixel profiles
   across the old arc (y≈450–490 at x≈0–40, and x≈985–1023) step by no more than about 3
   levels. Away from the corners, the image matches the old one flattened onto `#0a0a0a`.
   Headless screenshots of `/glimpse/` and `/portfolio/` show the image filling its frame.

## Before merging

- Confirm that the Cloudflare Pages `HUGO_VERSION` is ≥0.146 extended, ideally 0.168 to
  match local. The owner has to check this in the dashboard; it can't be verified from
  the repo.

## Out of scope / follow-ups

- A 1200×630 JPG/PNG share image (`og_image`) per project. Until then, project pages share
  the site default.
- Real long-form copy for each project page (most have no `long_description` today).
- Actual privacy policies.
- Pre-existing deprecation warnings: libsass → dartsass, and `.Site.LanguageCode`.
- `.gitignore` still lists `old/` and Firebase paths; `README.md` still says "built with
  React"; `firebase.json`/`database.rules.json` and an empty `.gitmodules` are unused.
- Unused theme layouts: `layouts/travel/`, `social/`, `categories/`, `posts/`, plus the
  `travel-timeline`/`search` partials.
