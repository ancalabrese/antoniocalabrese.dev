# Plan: Site-wide polish (About, Blog, 404, Footer, and frameless Home)

Branch: `home-redesign` (continuing on worktree `../antoniocalabrese.dev-home-redesign` per owner request to keep the site-wide glow-up on the same worktree; stacked on `memoji-logo`, warning count compared against `main`)

## Goals

1. Update `params.aboutMe` to owner-supplied copy (Android Enterprise at Google, Go, agentic workflows), add `params.social_icons.medium`, and remove `Resume` from `[[params.nav]]`.
2. Make the home page (`/`) frameless by omitting `<nav>` on `.IsHome` (desktop and mobile), adding an `About me` `.hero-cta` pill alongside `Explore projects`, extracting a shared `layouts/partials/social-icons.html` partial, and guarding `setupNavigation()` in `assets/js/main.js` when `.nav-links` is absent.
3. Bring `/about/`, `/blog/`, `/404.html`, and the site footer into the same clean, CSS-variable-driven visual system as `/` and `/portfolio/`.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Config updates (`hugo.toml`) | Update `params.aboutMe` to the owner-supplied copy (Commit 2's diff is authoritative; bookended with `👨🏻‍💻` and `🚀`), add `params.social_icons.medium = "https://medium.com/@ancalabrese"` (matching existing `params.social`, which already feeds JSON-LD `sameAs`), and remove `Resume` from `[[params.nav]]` | Keeps bio current, gives direct Medium access from social icons on `/` and `/about/`, and drops the unused Resume nav link |
| Shared `social-icons.html` partial | Extract the monochrome `currentColor` social icon row (Email, GitHub, LinkedIn, Medium, optional Instagram) into `layouts/partials/social-icons.html` with `aria-hidden="true"` on SVGs and `aria-label` on links (`target="_blank" rel="noopener"` on outbound links). `AGENTS.md` is intentionally unchanged (its layout table is a high-level directory index, not a per-partial list) | Eliminates duplicated SVG markup between `layouts/index.html` and `layouts/about/list.html` |
| Frameless Home, JS guard & `nav + main` | Guard `{{ partial "header.html" . }}` in `layouts/_default/baseof.html` with `{{ if not .IsHome }}`, remove the now-redundant `{{ if not .IsHome }}` check inside `layouts/partials/header.html`, guard `if (!navLinksContainer) return;` in `assets/js/main.js:setupNavigation()` so pressing Escape on `/` never throws a `TypeError`, scope `margin-top: 80px` in `assets/scss/main.scss` to `nav + main`, and set `.hero { min-height: 100vh; min-height: 100svh; padding: 3.5rem 0; }`. Trade-off: `/blog/` is reached from inner-page nav while `/` links directly to Medium (where all articles live) via the Medium social icon | Eliminates top chrome on `/` without breaking Escape handling or mobile viewport height, while keeping full nav + memoji avatar on inner pages |
| Home hero buttons | Group `Explore projects` and `About me` (both internal `.hero-cta` links, so no `target="_blank"`) inside `.hero-buttons` inside `.hero-actions` (`flex-direction: column`), with `social-icons.html` on the row beneath | Gives both primary destinations equal clarity without crowding buttons and icons onto one line |
| Editorial `/about/` | Replace the rigid 2-column sidebar + double gradient bars in `layouts/about/list.html` with a single-column editorial layout (`max-width: 720px`): compact header (`84px` circular photo with `width="84" height="84" decoding="async"` + `<h1>` + monospace subtitle/location), individual `<p>` paragraphs split on newlines from `params.aboutMe`, and an `.about-actions` row reusing `.hero-cta` (`Get in touch` linking to `params.social_icons.email` so it stays in sync with the email icon) + `partials/social-icons.html`. Remove the entire hidden `<svg aria-hidden="true" style="...">` `#icon-gradient` block from `layouts/_default/baseof.html` | Matches the relaxed typography and spacing of `/` and `/<slug>/`, removes dead SVG defs, avoids `params.contact` drift, and prevents CLS |
| Glass-card `/blog/` | Update `layouts/blog/list.html` and `.blog-*`/`.article-*` styles in `assets/scss/main.scss` to use semantic `<header>`, `var(--glass-bg)`/`var(--glass-border)` cards with cyan/purple hover glow matching `.project-card`, a `40×40` rounded `.article-emoji` tile (`aria-hidden="true"`), `.article-source` pill matching `.project-card__badge`, `:focus-visible` ring, and wrapping descriptions on mobile | Unifies `/blog/` with `/portfolio/` and improves mobile readability |
| Minimal `/404.html` | Replace the old hardcoded `nomad-tech` terminal in `layouts/404.html` (which had inline hex colours and broken `/posts/` and `/social/` links) with a minimal `.not-found` page (`404`, `"Page not found."`, `.hero-cta` `"Back home"` link to `/`) using CSS variables only | Preserves a real HTTP 404 for SEO/Cloudflare Pages while matching the site's design system and fixing broken links |
| Footer styles | Replace inline `style="..."` attributes in `layouts/partials/footer.html` with `.site-footer` in `assets/scss/main.scss` using `var(--bg-primary)`, `var(--glass-border)`, and `var(--text-secondary)` | Removes hardcoded colours from layouts per `AGENTS.md` |

## Ordered commits

1. **Plan:** Add `docs/plans/2026-12-30-site-pages-polish.md`.
2. **Config:** Update `params.aboutMe`, add `params.social_icons.medium`, and remove `Resume` from `[[params.nav]]` in `hugo.toml`.
3. **Frameless home & shared social icons:** Add `layouts/partials/social-icons.html`, add `About me` pill to `layouts/index.html`, omit `<nav>` on `.IsHome` in `layouts/_default/baseof.html`, simplify `layouts/partials/header.html`, guard `navLinksContainer` in `assets/js/main.js`, and update `nav + main` / `.hero` (`100svh`) / `.hero-buttons` in `assets/scss/main.scss`.
4. **About page redesign:** Switch `layouts/about/list.html` to the single-column editorial layout using `partials/social-icons.html` and `params.social_icons.email`, remove the entire hidden `#icon-gradient` `<svg>` block from `layouts/_default/baseof.html`, and update `.about-*` styles in `assets/scss/main.scss`.
5. **Blog page polish:** Update `layouts/blog/list.html` and `.blog-*`/`.article-*` styles in `assets/scss/main.scss` to match the glass-card aesthetic.
6. **Minimal 404 page:** Replace `layouts/404.html` and add `.not-found` styles in `assets/scss/main.scss`.
7. **Footer cleanup:** Replace inline styles in `layouts/partials/footer.html` with `.site-footer` in `assets/scss/main.scss`.

## Verification

- Every commit builds cleanly with `hugo --gc --minify -d <scratch>` with the same warning count as `main` and zero errors.
- JSON-LD on `/`, `/about/`, `/blog/`, and `/portfolio/` parses via `python3 -m json.tool`; verify `/about/` Person `description` (`aboutMe | truncate 200`) is valid JSON and does not split an emoji/grapheme, and `sameAs` includes `https://medium.com/@ancalabrese`.
- Rendered `/index.html` omits `<nav>`, includes `Explore projects`, `About me`, and Email/GitHub/LinkedIn/Medium icons, and pressing Escape on `/` causes no JS `TypeError` (verified by code inspection / headless check).
- Inner pages (`/portfolio/`, `/about/`, `/blog/`, `/404.html`) render `<nav>` with the memoji avatar and without `Resume`.
- Rendered `/about/` shows the updated bio paragraphs, `84×84` photo attributes, `mailto:` from `params.social_icons.email`, and Medium icon; `#icon-gradient` is absent from `layouts/` and rendered output.
- Rendered `/404.html` keeps `<title>` and meta description from `seo.html`, renders `<nav>`, has no inline `style=` attributes, and has no `/posts/` or `/social/` links; `footer.html` has no inline styles.
- Mobile-width check confirms `/` `.hero-buttons` and `/about/` `.about-header` stack/wrap cleanly without overflow.
