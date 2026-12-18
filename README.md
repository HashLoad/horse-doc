# horse-doc

Official documentation for [Horse](https://github.com/HashLoad/horse) — a fast, minimalist, Express-inspired web framework for Delphi and Free Pascal (Lazarus).

The published site is **https://hashload.github.io/horse-doc/** — Portuguese at `/`, English at `/en/`.

This repository contains only the documentation source. The framework itself lives in [HashLoad/horse](https://github.com/HashLoad/horse).

> 🇧🇷 Read this file in Portuguese: [LEIAME.md](LEIAME.md)

## How the site is built

- [MkDocs](https://www.mkdocs.org/) 1.6.1 with the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme 9.7.7
- [mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n) 1.3.1 for the two languages — Portuguese is the default language, English is the translation
- Every page exists in both languages: `docs/page.md` (pt) and `docs/page.en.md` (en). The plugin builds both languages together in a single run.

## Requirements

- **Python 3.12** or newer (the CI workflows use Python 3.12 — see `.github/workflows/blank.yml`)
- `pip` (ships with Python)
- No other tooling is needed: the virtual environment uses Python's built-in `venv` module.

## Run locally

```bash
# 1. Clone the repository
git clone https://github.com/HashLoad/horse-doc.git
cd horse-doc

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

# 3. Install the dependencies
pip install -r requirements.txt

# 4. Start the local server (live reload on every save)
mkdocs serve
```

Open **http://127.0.0.1:8000** in your browser. That is the MkDocs default address — no custom port is needed.

To serve on another address, pass it explicitly, for example `mkdocs serve -a localhost:8080`.

## Build

```bash
mkdocs build
```

This generates the static site in `site/`. The directory is ignored by git (see `.gitignore`) — it is a build artifact, never committed.

To catch warnings (broken internal links, missing pages) before opening a pull request, run the strict build locally:

```bash
mkdocs build --strict
```

## How the site is published

Publishing is automatic — nobody deploys by hand:

| Event | Workflow | What happens |
|---|---|---|
| Push to `master` | `.github/workflows/blank.yml` | Installs `requirements.txt`, runs `mkdocs build`, then `mkdocs gh-deploy --force`, which publishes the result to the `gh-pages` branch (GitHub Pages). |
| Pull request to `master` | `.github/workflows/build-check.yml` | Installs `requirements.txt` and runs `mkdocs build`. It only checks that the site builds — it never publishes anything. A failing build blocks the PR. |

In short: merge to `master` and the site updates by itself within a few minutes.

## Add a new page

Every page must exist in **both languages** — a page without its translation is not accepted. The `mkdocs-static-i18n` plugin falls back to the Portuguese content for pages missing an `.en.md` file, so an untranslated page would silently show up in Portuguese on the English site.

1. Create the two files, with the same structure and an H1 title in each language:
   - `docs/<path>/my-page.md` — Portuguese (default language, no suffix)
   - `docs/<path>/my-page.en.md` — English
2. Add the page **once** to the `nav` in `mkdocs.yml` (the nav is written in Portuguese; the English page title comes from the H1 of the `.en.md` file):
   ```yaml
   nav:
     - Guide:
         - routing.md
         - guide/my-page.md
   ```
3. If you created a **new section**, translate its title in the `nav_translations` of the `en` locale, in the `i18n` plugin block of `mkdocs.yml`:
   ```yaml
   plugins:
     - i18n:
         languages:
           - locale: en
             nav_translations:
               Guide: "Guide"
               My New Section: "My New Section"
   ```
4. Never create `*.pt.md` files — Portuguese is the default language and uses no suffix.
5. Run `mkdocs serve` and check both `/my-page/` and `/en/my-page/` before opening the PR.

### Where pages live

| Directory | Contents |
|---|---|
| `docs/` | Pages at the site root: home, getting started, guides (`guide/`), API reference (`api/`), providers (`providers/`, hub at `providers.md`), FAQ |
| `docs/middlewares/` | Middleware pages (catalog, concept guides, one page per middleware) |
| `docs/assets/` | Images used by the pages (e.g. the Horse logo) |
| `includes/` | Snippets shared by the pages (abbreviations, included with `--8<--`) |

## Repository structure

| Path | What it is |
|---|---|
| `docs/` | All documentation pages (Markdown, pt + en) |
| `includes/` | Shared snippets included in the pages |
| `mkdocs.yml` | Site configuration: theme, plugins (including i18n), `nav`, `nav_translations` |
| `requirements.txt` | Pinned Python dependencies (`mkdocs==1.6.1`, `mkdocs-material==9.7.7`, `mkdocs-material-extensions==1.3.1`, `mkdocs-static-i18n==1.3.1`) |
| `.github/workflows/blank.yml` | Deploy to GitHub Pages on push to `master` |
| `.github/workflows/build-check.yml` | Build check on pull requests to `master` |
| `README.md` | This file (English) |
| `LEIAME.md` | Same content in Portuguese |

## Contributing

See the [Contributing guide](https://hashload.github.io/horse-doc/guidelines/) (source: [`docs/guidelines.md`](docs/guidelines.md)).

The short version: fork the repository, create a branch, make your change (in both languages, as described above), check that `mkdocs build` passes, and open a pull request to `master`.

## Community

- **Telegram:** https://t.me/hashload
- **YouTube:** https://www.youtube.com/channel/UCl4IApn7H4mZ1V-nmNijL6A
- **Discord:** https://discord.gg/VBBPhv6m
- **Horse framework:** https://github.com/HashLoad/horse
- **Issues for this documentation:** https://github.com/HashLoad/horse-doc/issues
