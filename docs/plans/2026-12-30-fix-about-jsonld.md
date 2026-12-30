# Plan: Fix HTML-escaped apostrophes and newlines in /about/ JSON-LD

Branch: `fix-about-jsonld` (worktree `../antoniocalabrese.dev-fix-about-jsonld`)

## Goals

1. Eliminate literal `&#39;` HTML entities and raw newlines in the `/about/` `ProfilePage` JSON-LD `mainEntity.description`.

## Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| JSON-LD serialization | Build the `/about/` `ProfilePage` JSON-LD as a Hugo `dict` (passing `$title` and `$description` as plain values and preserving every `mainEntity` field including `@id`, `image`, `jobTitle` with its `subtitle` fallback, `worksFor`, `address`, `knowsAbout`, `description`, and `sameAs`) and emit it with `{{ $profile | jsonify | safeJS }}`. Other page-type blocks in `seo.html` that still interpolate `$title`/`$description` are intentionally out of scope | `html/template` string interpolation escapes `'` as `&#39;` inside `<script>`; `jsonify | safeJS` emits valid JSON with real apostrophes while keeping the diff scoped to `/about/` |
| Newline normalization | Collapse whitespace/newlines in `.Site.Params.aboutMe` (`replaceRE "\\s+" " "` + `strings.TrimSpace` + `truncate 200`, keeping Hugo's ` …` suffix and leading `👨🏻‍💻` as current behavior) before assigning to `mainEntity.description` | Produces clean single-line prose for structured-data consumers without changing existing truncation behavior |

## Ordered commits

1. **Plan:** Add `docs/plans/2026-12-30-fix-about-jsonld.md`.
2. **Fix `/about/` JSON-LD:** Emit the `/about/` `ProfilePage` JSON-LD via `dict` + `jsonify | safeJS` with whitespace-normalized `aboutMe` in `layouts/partials/seo.html`.

## Verification

- Both commits build cleanly with `hugo --gc --minify -d <scratch>` with no new warnings beyond the known pre-existing deprecations (`css.Sass` / `@import` and `.Site.LanguageCode`) and zero errors.
- Rendered `/about/index.html` JSON-LD parses cleanly via `python3 -m json.tool`, preserves all existing fields (`@context`, `@type`, `name`, `description`, `url`, and `mainEntity` with `@id`, `name`, `image`, `jobTitle` + `subtitle` fallback, `worksFor`, `address`, `knowsAbout`, `description`, `sameAs`), and `mainEntity.description` contains `I'm` with zero `&#39;` entities or `\n` newlines.
