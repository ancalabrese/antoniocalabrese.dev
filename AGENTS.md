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
| `hugo.toml` | Site config, plus site-wide data in `[params]`: nav, social links, projects, blog articles |
| `content/about/`, `content/blog/` | Single-page sections. Their data comes from `[params]` |
| `content/portfolio/_index.md` | The `/portfolio/` listing page |
| `layouts/` | All templates. `partials/seo.html` holds every meta tag and all JSON-LD |
| `assets/scss/main.scss` | All styles. CSS custom properties are defined in `:root` |
| `static/` | Copied as-is: images, `robots.txt`, `app-ads.txt` |
| `archetypes/` | Front-matter templates for `hugo new` |
| `i18n/` | Theme strings (`en` is the only language in use) |
| `docs/plans/` | Implementation plans (see workflow) |

`layouts/travel/`, `social/`, `categories/` and `posts/` are unused theme leftovers. No
content renders through them. Do not mistake them for live code.

## Conventions

- **Never hardcode colours in layouts.** Use the CSS variables in `main.scss` (`--primary-color`,
  `--secondary-color`, `--bg-*`, `--text-*`, `--glass-*`). Put styles in `main.scss`, not in
  inline `<style>` blocks.
- **SEO is a feature, not an afterthought.** Every page type needs a `title`, a
  `description` of about 160 characters or less, a canonical URL, OG/Twitter tags and
  valid JSON-LD, all from `partials/seo.html`. After touching it, check the rendered
  JSON-LD parses, for example with `python3 -m json.tool`.
- Escape user-facing strings that land in JSON-LD with `jsonify` rather than
  hand-quoting them.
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
