# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Sanjay Saha's personal academic website — a Hugo site built on the **Hugo Blox** "Academic CV" template. There is almost no hand-written code here: the site is content (Markdown + YAML) plus configuration. The theme, layouts, and blocks come from Hugo Modules pulled at build time.

Deployed to GitHub Pages from `main` via `.github/workflows/deploy.yml`. `baseURL` in `config/_default/hugo.yaml` is `https://sanjaysaha.info/`. A `netlify.toml` also exists for Netlify/deploy-preview builds.

## Commands

```bash
pnpm install          # pnpm is the declared package manager (packageManager: pnpm@10.14.0)
pnpm dev              # hugo server --disableFastRender  → http://localhost:1313
pnpm build            # hugo --minify && pagefind --site public
pnpm run pagefind     # regenerate the search index only
```

There are no tests, linters, or type checks in this project.

Toolchain notes:
- Hugo **extended** is required, and **Go must be installed** — the theme is a Go module dependency (`go.mod`), not a vendored `themes/` directory.
- The canonical Hugo version is pinned in `hugoblox.yaml` (`build.hugo_version`). CI greps that file for it; Netlify pins its own copy in `netlify.toml` under `HUGO_VERSION`. Keep those two in sync when bumping.
- `pnpm` may not be installed locally; `npx pnpm ...` or `npm` works, but prefer pnpm so `pnpm-lock.yaml` stays authoritative.
- Module updates: `hugo mod get -u ./...` then `hugo mod tidy`.

## Architecture

### The theme lives outside the repo

`config/_default/module.yaml` imports three Hugo Modules:

- `blox-tailwind` — the actual theme: all layouts, block partials, and Tailwind v4 styles
- `blox-plugin-netlify` — generates `_headers` / `_redirects` (see the `headers`/`redirects` outputs in `hugo.yaml`)
- `blox-plugin-reveal` — Reveal.js slides support

So when a block or layout misbehaves, the source is in the Hugo module cache, not in this repo. Find it with `hugo mod vendor` or by inspecting `$(go env GOMODCACHE)/github.com/!hugo!blox/...`. Local `layouts/` and `assets/` are **overrides** that shadow module files of the same path.

### Two kinds of pages

1. **Landing pages** — front matter `type: landing` plus a `sections:` list. Each entry is a `block:` (e.g. `resume-biography-3`, `markdown`, `collection`, `resume-experience`) with `content:` and `design:` maps. The page body is usually empty; all content is in front matter. Examples: `content/_index.md` (homepage), `content/experience.md`, `content/projects/_index.md`, `content/courses/_index.md`.
2. **Regular content sections** — `_index.md` with a `view:` key selecting the list rendering (`article-grid`, `citation`, `card`). Examples: `content/blog/`, `content/publications/`, `content/events/`.

Adding a section to the homepage means appending a block to `sections:` in `content/_index.md` — not creating a new file.

### The author profile is the single source of truth

`data/authors/me.yaml` (schema `hugoblox/author/v1`) holds name, role, bio, affiliations, social links, interests, education, experience, skills, languages, and awards. Resume blocks reference it by folder/slug: `content: { username: me }`. To change what appears in the bio, experience timeline, skills, or awards sections, edit `me.yaml` — not the page front matter.

`content/authors/_index.md` sets `build.render: never` with a cascade, so author profile pages are intentionally not published. Removing those settings would publish them.

### Configuration split

- `config/_default/hugo.yaml` — Hugo engine settings: baseURL, taxonomies (`authors`, `tags`, `publication_types`), outputs, pagination, image processing.
- `config/_default/params.yaml` — everything theme-facing, under a single `hugoblox:` key (schema 2.0): identity/SEO, theme mode and colors, typography, header/footer style, analytics, comments, search, security headers, copyright.
- `config/_default/menus.yaml` — nav links. Most are commented out; only **Bio** and **Experience** are live.
- `config/_default/languages.yaml` — single-language (`en`) today; multilingual scaffolding is commented out.

### Injecting into `<head>`

Drop an `.html` file into `layouts/_partials/hooks/head-end/`. Hugo Blox renders every file in that directory. `github-button.html` is the existing example.

### Assets vs static

- `assets/media/` — images processed by Hugo (author avatars, icons). Referenced by filename in front matter.
- `static/uploads/` — served verbatim. The homepage "Download CV" button points at `uploads/Resume_Sanjay_Saha.pdf`.

## Publications

Publications live in `content/publications/<slug>/index.md`, each with `publication_types` (CSL type strings), `authors` (a `me` entry expands to the linked author profile), `abstract`, and optional `cite.bib` / PDF alongside.

`.github/workflows/import-publications.yml` runs the `academic` CLI on pushes that touch a root-level `publications.bib`, opening a PR with the converted Markdown. Two caveats: **`publications.bib` does not currently exist**, and the workflow writes to `content/publication/` (singular) while this site's content is in `content/publications/` (plural). Reconcile the path before relying on that automation.

## Conventions

- `*.backup.md` / `*.backup.png` are kept-around originals (`content/_index.backup.md`, `assets/media/authors/renameme.backup.png`). Hugo treats `.backup` as an unconfigured language code and skips those pages. Don't treat them as live content.
- Generated and ignored: `public/`, `resources/`, `hugo_stats.json`, `.hugo_build.lock`, `assets/jsconfig.json`, `pagefind/`. Never edit or commit these.
- The template still ships demo content (`content/blog/get-started`, `content/courses/hugo-blox`, `content/projects/{pandas,pytorch,scikit}`, `content/publications/{conference-paper,journal-article,preprint}`, `content/events/example`) — useful as front-matter reference, but it is placeholder text, not the owner's real work.
