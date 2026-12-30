# AGENTS.md

Guidance for coding agents (Claude Code, Codex, etc.) working in this repository.
`CLAUDE.md` only imports this file. Keep all instructions here.

## What this is

Antonio Calabrese's personal site, [antoniocalabrese.dev](https://antoniocalabrese.dev).
It is a Hugo static site. It was migrated from React. The React source is preserved on the
`react` branch, not in this tree.

- Hugo **Extended** is required (SCSS pipeline). Developed against v0.168.
- The theme is **vendored, not a submodule**. The layouts started from
  [nomad-tech](https://github.com/m03315/nomad-tech) but are now owned here: edit
  `layouts/` and `assets/` directly. There is no `themes/` directory.
- Hosting is **Cloudflare Pages**, which builds from the repo on push to `main`. No build
  config is checked in. The Hugo version comes from the `HUGO_VERSION` environment
  variable in the Cloudflare dashboard. It must be at least the version you develop
  against (0.168 extended). The project permalinks need ≥0.144, and the template lookup
  rules need ≥0.146. When a change depends on a newer Hugo feature, tell the user to check
  that variable before merging.
- `public/` is build output and is git-ignored.
- `firebase.json`, `database.rules.json` and the Firebase entries in `.gitignore` are
  leftovers from the old Firebase hosting. They are unused.

## Commands

```bash
hugo server -D                      # dev server at http://localhost:1313, drafts included
hugo --gc --minify                  # production build into public/
```

A change is not done until a production build passes. It must add **no new warnings or
errors** compared to `main`. Two deprecation warnings are known and pre-existing: libsass
`css.Sass`, and `.Site.LanguageCode`.

## Layout of the repo

| Path | What lives there |
|------|------------------|
| `hugo.toml` | Site config, plus site-wide data in `[params]`: nav, social links, blog articles |
| `content/about/`, `content/blog/` | Single-page sections. Their data comes from `[params]` |
| `content/portfolio/_index.md` | The `/portfolio/` listing page |
| `content/portfolio/<slug>/` | One branch bundle per project, served at **`/<slug>/`** (see below) |
| `layouts/` | All templates. `partials/seo.html` holds every meta tag and all JSON-LD |
| `assets/scss/main.scss` | All styles. CSS custom properties are defined in `:root` |
| `static/` | Copied as-is: images, `robots.txt`, `app-ads.txt` |
| `archetypes/` | Front-matter templates for `hugo new` |
| `i18n/` | Theme strings (`en` is the only language in use) |
| `docs/plans/` | Implementation plans (see workflow) |

`layouts/travel/`, `social/`, `categories/` and `posts/` are unused theme leftovers. No
content renders through them. Do not mistake them for live code.

### Projects

Each project is a branch bundle at `content/portfolio/<slug>/_index.md`. The front matter is
the data the cards and the structured data read from: `title`, `description`, `weight`,
`featured`, `emoji`, `tags`, `action_label`, `action_url`, plus optional `icon` (a 128×128
WebP at `static/images/projects/<slug>-icon.webp`, set as
`icon: "/images/projects/<slug>-icon.webp"`; falls back to `emoji` and also supplies the
structured-data `"image"`), `badge` (featured card pill; defaults to the first tag),
`app_category` (a Google `applicationCategory` value for Play apps), and `og_image`.
`description` is required, and the build fails without it. The Markdown body is the
long-form content of the project page. `hugo.toml` `[permalinks]` lifts these bundles to the
site root, so `content/portfolio/glimpse/` is served at `/glimpse/`. They render with
`layouts/portfolio/project.html`, which is selected by a `cascade` in
`content/portfolio/_index.md`. Do not add a `layouts/portfolio/section.html`: it would also
take over `/portfolio/`.

- **The slug is a public URL.** Pick it once. Never rename it: Play Console privacy-policy
  links and search results point at it.
- A slug must not collide with a top-level section (`about`, `blog`, `portfolio`), or
  with anything at the top of `static/` (`images`, `robots.txt`, …) or generated there
  (`index.xml`, `sitemap.xml`, `404.html`). The portfolio template fails the build if it
  does.
- Project-specific pages go **flat** inside the bundle as leaf pages, for example
  `content/portfolio/glimpse/privacy-policy.md`, which is served at
  `/glimpse/privacy-policy/`. Do not nest further sections inside a project; the
  permalink rules do not support it. Create one with:
  ```bash
  hugo new content/portfolio/glimpse/privacy-policy.md --kind project-page
  ```
  It starts as a draft. When it is ready:
  - fill in `description` (the build fails without it);
  - remove `draft: true`;
  - set `lastmod` to the publish date. Bump `lastmod` again on every substantive change
    to the text, because it is shown as "Last updated".

  It renders with `layouts/portfolio/single.html`. That template prints the app name above
  the `<h1>` title, so the body must not start with its own `# Heading`. The
  project page links to the sub-page automatically. Its `<title>` and JSON-LD name the
  app ("Privacy Policy – Glimpse: Photo Widgets").
- **Privacy policies for Play.** Paste `https://antoniocalabrese.dev/<slug>/privacy-policy/`
  into Play Console, and never rename that file afterwards. The text must come from the
  owner. Never invent it. Play expects the page itself, in HTML (not a link to a PDF), to:
  - name the app and the developer;
  - give a privacy contact;
  - say what data is collected and shared;
  - say how long data is kept;
  - say how users can request deletion.
- Card order on `/portfolio/` is `weight`, lowest first. `featured: true` puts a project in
  the top grid (max 4).

## Conventions

- **Never hardcode colours in layouts.** Use the CSS variables in `main.scss` (`--primary-color`,
  `--secondary-color`, `--bg-*`, `--text-*`, `--glass-*`). Put styles in `main.scss`, not in
  inline `<style>` blocks.
- **SEO is a feature, not an afterthought.** Every page type needs a `title`, a
  `description` of about 160 characters or less, a canonical URL, OG/Twitter tags and
  valid JSON-LD, all from `partials/seo.html`. After touching it, check the rendered
  JSON-LD parses, for example with `python3 -m json.tool`.
- Inside `<script type="application/ld+json">`, either write string values as
  `"name": "{{ .Title }}"`, because html/template already escapes them into valid JSON, or
  build a `dict`/`slice` and emit it with `{{ $obj | jsonify | safeJS }}`. **Never** use a
  bare `jsonify` there, because it double-encodes into a string.
- Outbound links: `target="_blank" rel="noopener"`.
- Analytics events use `gtag(...)` and only fire in production builds. Reuse an existing
  event name before inventing a new one.
- Match the existing code style. Comments explain *why*, sparingly.

## Workflow (required for every change)

Only typo and copy-only text edits are exempt.

1. **Work in a git worktree on a feature branch.** Never commit straight to `main`.
   ```bash
   git worktree add -b <branch> ../antoniocalabrese.dev-<branch> main
   ```
2. **Plan first.** Write the plan to `docs/plans/YYYY-MM-DD-<topic>.md`: goal, decisions
   and their reasons, the ordered commit list, and how each step is verified. Commit it
   first. The plan is the reviewer's reference for intent.
3. **One logical change per commit**, and each commit builds cleanly on its own.
4. **Every commit is reviewed by a separate review agent before moving on.**
   - Give the reviewer: this `AGENTS.md`, the plan, the commit (`git show <sha>`), and
     permission to read any file and run `hugo` in the worktree.
   - The reviewer checks: correctness of the rendered output, the plan's intent, the conventions above, SEO and structured-data
     validity, accessibility, and scope creep. It replies with a numbered list of findings,
     each marked **blocking** or **nit**, or with exactly `LGTM`. To check the rendered
     output, it builds with `hugo --gc --minify -d <scratch dir>` and inspects that
     directory. It must not modify files or git state.
   - Address every finding. Fix it and amend the commit, or reply with a concrete reason
     for not changing it.
   - Re-review with a **fresh** reviewer. Give it the same context plus the previous
     findings and your responses. Repeat until `LGTM`.
   - Only then start the next commit.
5. **Do not push, open PRs, or merge** unless the user asks. Report back with the branch,
   the commit list, and anything left open.
