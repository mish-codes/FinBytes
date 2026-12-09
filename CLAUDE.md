# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Jekyll blog published to GitHub Pages at https://mish-codes.github.io/FinBytes/. Python/C++ examples referenced in posts live in sibling repos (e.g. `quant_lab`) — **this repo contains no executable Python code**, only the blog source in `docs/` and Ruby validation scripts in `scripts/`.

License: CC0 1.0 Universal.

## Commands

### Local Jekyll dev
```bash
cd docs && bundle exec jekyll serve --future
```
`_config.yml` sets `future: true`, so posts with a future date are built and published (locally and on the live site); `--future` is redundant but harmless.

### Etymology data
The etymology graph at `/quant-lab/etymology/` (source `docs/etymology.html`; embeddable copy `docs/etymology-embed.html` at `/quant-lab/etymology/embed/`) is powered by `docs/_data/etymology.yml`. Entries tagged `source: wiktionary` are adapted from Wiktionary (CC BY-SA 4.0); keep the attribution line on the page. Validate after edits:
```bash
ruby scripts/validate_etymology.rb docs/_data/etymology.yml
```
Minitest suite lives in `scripts/test_validate_etymology.rb` (run with `ruby scripts/test_validate_etymology.rb`). Schema + language codes are documented in `docs/_data/etymology.README.md`.

### Deploy
Pushing to `master` triggers `.github/workflows/pages-deploy.yml` (Ruby 3.3, builds `docs/` with `JEKYLL_ENV=production`, deploys via `actions/deploy-pages@v4`). No manual step.

## Architecture

### Theme
`jekyll-theme-chirpy ~> 7.0` (see `docs/Gemfile`). **Do not hand-roll nav, sidebar, or post chrome** — Chirpy provides them. The only custom includes are `comments.html`, `graph-overlay.html`, `metadata-hook.html`, and `sidebar.html` (augmenting, not replacing, the theme). The custom 404 page lives at `docs/assets/404.html` so it overrides Chirpy's own `assets/404.html` (both use `permalink: /404.html`; a top-level `docs/404.html` loses that conflict and never ships).

### Collections (`docs/_config.yml`)
Four custom collections beyond `_posts`:

| Collection | Dir | Permalink |
|---|---|---|
| `tabs` | `_tabs/` | theme default (sort_by: order) |
| `cpp` | `_cpp/` | `/cpp/:name/` — defaults to `layout: cpp-post` |
| `quant_lab` | `_quant_lab/` | `/quant-lab/:name/` |
| `notes` | `_notes/` | `/notes/:name/` (Deep Dives; public, linked from the nav. Was `_private/` until Dec 2026; `docs/assets/404.html` redirects old `/private/<name>/` links to `/notes/<name>/` and a bare `/private/` to `/cheatsheets/`) |

`_posts/` defaults to `layout: post`, `comments: true`, `toc: true`.

### Key layouts (`docs/_layouts/`)
- `cpp-post.html` — tabbed layout for C++ series posts
- `quant-lab-project.html` — five-tab layout: concept / python / cpp / csharp / comparative. Each tab body comes from a front-matter field (`page.concept_content`, `page.python_content`, …).
- `quant-lab-mini.html`, `quant-lab-capstone.html` — sibling variants
- `python-reference-post.html` — tabbed layout used by most `_notes/` (tabs declared in front matter as `tabs: [{id, label}]`, bodies in `<div id="tab-<id>">`)
- `embed.html` — minimal chrome for embeddable pages (etymology graph etc.)

### Tabs / index pages
Top-nav index pages live in `_tabs/`: `sitemap.html` (the home page, `/`), `quant-lab.md`, `python.md`, `deep-dives.html` (index of `_notes/`, at `/notes/`), `design.md`, `comparisons.md`, `math-finance.md`, `misc.md` (Tech Stack, `/tech-stack/`), `about.md`, `demo.md` and `github.md`. The C++ index is `docs/cpp.html` (`/cpp/`, not a nav tab). `_pages/` holds standalone pages outside the nav: currently `cheatsheets.html` (`/cheatsheets/`, listing the PDFs in `docs/assets/cheatsheets/`). Personal study plans don't belong in this public repo (the old ones are archived outside it).

### Liquid date gotcha
When filtering/comparing post dates in Liquid, always normalize first:
```liquid
{% assign pd = p.date | date: "%Y-%m-%d" %}
{% if pd >= "2026-01-01" %}...{% endif %}
```
Never compare `p.date` (a Time object) directly to a string. Currently used in `docs/cpp.html` and `docs/_tabs/design.md`.

### Drafts
There is no `docs/_drafts/` folder: unpublished drafts (old WordPress imports) are kept outside this public repo, in a private archive. Don't add drafts or other unpublished material here; anything committed is public.

## Git workflow

Work on `working`, merge to `master`, let GitHub Pages redeploy. Full "commit and deploy" sequence:
1. `git add .`
2. `git commit -m "<message>"`
3. `git push origin working`
4. `git checkout master`
5. `git merge working --no-verify -m "<same message>"` — `--no-verify` is required because a global pre-commit hook blocks direct master activity in repos that have a `working` branch
6. `git push origin master`
7. `git checkout working` — always end on `working`

**Never commit `docs/_site/`** (it's the Jekyll build output).
