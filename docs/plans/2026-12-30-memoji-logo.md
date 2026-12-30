# Plan: Replace AC logo and favicon with memoji assets

Branch: `memoji-logo` (worktree `../antoniocalabrese.dev-memoji-logo`)

## Goals

1. Replace the `AC` SVG favicon (`static/favicon.svg`) with a round white-dot memoji favicon set derived from `static/images/memoji.webp`, following browser, iOS, and Google Search favicon guidelines.
2. Replace the `AC` text logo in the site navbar with a crisp, lightweight memoji avatar derived from `static/images/memoji.webp`.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Tool & reproducible crop | Use system ImageMagick (`/usr/bin/magick`, already installed). Fit the full `static/images/memoji.webp` (`751×1096`, head + laptop) anchored at the bottom (`-background none -gravity south -extent 1150x1150`) | Keeps the full memoji (head + PC) recognizable inside a circular badge with the laptop flush against the bottom curve and breathing room above the hair |
| Favicon assets & shape | Composite the `1150×1150` full memoji onto a 135° brand-gradient circle (`#00d4ff` → `#9d50bb`, transparent outside the circle) for `static/favicon.ico` (multi-size 16×16, 32×32, 48×48), `static/favicon-32x32.png`, and `static/favicon-48x48.png`. Composite onto an opaque 135° brand-gradient square for `static/apple-touch-icon.png` (180×180). Delete `static/favicon.svg` | Matches the site's cyan→purple brand palette, stays crisp at 16px in both light and dark browser tabs, and complies with Google Search's 48px-multiple rule and Apple's opaque `apple-touch-icon` guideline. None of the new top-level `static/` filenames clash with any project slug |
| `head.html` `<link>` tags | Replace `<link rel="icon" type="image/svg+xml" href="/favicon.svg">` with:<br>`<link rel="icon" href="/favicon.ico" sizes="32x32">`<br>`<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">`<br>`<link rel="icon" type="image/png" sizes="48x48" href="/favicon-48x48.png">`<br>`<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">` | Using `sizes="32x32"` (rather than `sizes="any"`) on `.ico` prevents Chrome from preferring `.ico` over the sharper `48x48` PNG while still providing universal fallback; explicit sizes satisfy Google Search and iOS |
| Navbar logo asset | Resize the `1150×1150` transparent full-memoji square to `static/images/logo-memoji.webp` at 80×80 WebP (quality 85, stripped metadata, target under 5 KB) | 2x Retina sharpness for the 40×40px navbar avatar at tiny file size |
| Config, template & a11y | Replace `params.logo = "AC"` in `hugo.toml` (only read in `header.html`) with `params.logoImage = "/images/logo-memoji.webp"`. In `layouts/partials/header.html`, render `<img src="{{ .Site.Params.logoImage }}" alt="" width="40" height="40" decoding="async">` inside `<a href="/" class="logo" aria-label="{{ .Site.Title }} - Home">` on inner pages only (`{{ if not .IsHome }}`) | Avoids repeating the hero memoji on the home page, keeps asset path in config, prevents CLS, and uses `alt=""` so screen readers announce the link's `aria-label` once without duplication |
| Navbar `.logo` SCSS | Replace `.logo`'s gradient-text rules (`font-size`, `background-clip: text`, `-webkit-text-fill-color`) with `display: inline-flex; align-items: center; border-radius: 50%;` plus a subtle hover transform and `:focus-visible` ring (`outline: 2px solid var(--secondary-color); outline-offset: 3px;`), and `.logo img { display: block; width: 40px; height: 40px; border-radius: 50%; background: linear-gradient(135deg, var(--primary-color), var(--secondary-color)); }`. Set `min-height: 40px` on `.nav-container` and `margin-left: auto` on `.nav-links` and mobile `.mobile-menu-btn` | Gives the near-black hair/outline crisp contrast against both the dark `--bg-primary` and `.scrolled` nav (matching the brand-gradient favicon), keeps nav links/menu right-aligned with no height jump on the home page, keeps visible keyboard focus, and uses only CSS variables (no hardcoded colours) |
| SEO & structured data | Leave `layouts/partials/seo.html` and JSON-LD unchanged (`params.ogImage` remains the social/schema image) | The memoji avatar is a UI/favicon icon, not a 1200×630 share card |

## Ordered commits

1. **Plan:** Add `docs/plans/2026-12-30-memoji-logo.md`.
2. **Memoji favicons:** Add `static/favicon.ico`, `static/favicon-32x32.png`, `static/favicon-48x48.png`, `static/apple-touch-icon.png`, remove `static/favicon.svg`, and update `layouts/partials/head.html`.
3. **Navbar memoji logo:** Add `static/images/logo-memoji.webp` and update `hugo.toml`, `layouts/partials/header.html`, and `assets/scss/main.scss`.

4. **Refinement:** Update plan and assets to full-memoji (`1150×1150` south-aligned) brand-gradient framing and hide the navbar logo on the home page (`{{ if not .IsHome }}`) with right-aligned nav layout stability.

## Verification

- Every commit builds cleanly with `hugo --gc --minify -d <scratch>` with the same warning count as `main` and zero errors.
- Confirm `favicon.svg` is absent from the build output and `magick identify` reports 16×16, 32×32, and 48×48 layers in `static/favicon.ico`.
- Inspect generated PNG/WebP assets visually and check the rendered navbar avatar on the dark nav (both top-of-page and `.scrolled` states) to verify clean circular masking, contrast, crispness, and `logo-memoji.webp` size under 5 KB.
- Confirm rendered HTML includes the new favicon `<link>` tags across all pages, omits `.logo` on home (`index.html`), and renders the navbar `<img>` (`width`, `height`, `alt=""`, `decoding="async"`) on inner pages (`/portfolio/`, `404.html`), with no remaining `favicon.svg` or `AC` logo references.
