---
title: Contributing
type: beginner
order: 1
---

# Contributing

Every contribution is welcome to **horse-doc** — a text fix, a translation, a new example or a new page. This guide explains how to report an issue, send a pull request and run the site locally.

## Before you start

- Check the [open issues](https://github.com/HashLoad/horse-doc/issues) to avoid duplicating work already in progress.
- For larger changes (a new page, a nav restructure, a tooling change), discuss them first on the Telegram channel [@hashload](https://t.me/hashload). Trivial changes — a typo, a formatting tweak — can go straight into a pull request.

## Reporting issues

Open an [issue](https://github.com/HashLoad/horse-doc/issues/new/choose) for questions, feature requests and bug reports. To make it easier to help, please include:

- What you expected to find and what you found (with the page link, when applicable);
- A reference or motivation, when the idea comes from another documentation (for example, a link to the corresponding Express or Fiber page);
- Steps to reproduce, in the case of a site bug.

## Pull requests

1. Fork the repository and clone your fork:

    ```bash
    git clone git@github.com:<your username>/horse-doc.git
    cd horse-doc
    ```

2. Create a branch from `master`:

    ```bash
    git checkout -b my-new-page
    ```

3. Make your changes, check the local build (below) and send the pull request to `master`.

Keep each pull request focused on a single subject. The build workflow (`build-check.yml`) runs `mkdocs build` on every PR to `master` — a PR with a broken build is not merged.

## Running the site locally

You need **Python 3.12** (the same version used by the repository workflows) and **git**.

```bash
# 1. Clone your fork and enter the repository directory
git clone git@github.com:<your username>/horse-doc.git
cd horse-doc

# 2. Install the dependencies (from the repository root)
pip install -r requirements.txt

# 3. Start the local development server
mkdocs serve
# The site is available at http://127.0.0.1:8000, with automatic reload

# 4. Check the full build before sending the PR
mkdocs build
```

Deployment to GitHub Pages happens automatically on every push to `master` (`mkdocs gh-deploy`).

## Bilingual rule

The site is published in **Portuguese (default) and English**:

- Every page needs both versions: `docs/page.md` (pt) and `docs/page.en.md` (en). Pages without an `.en.md` fall back and appear in Portuguese on the English site.
- The page H1 is the title shown in the navigation — keep the H1 of the English version translated.
- Include the abbreviations snippet at the end of every page:

    ```md
    --8<-- "includes/abbreviations.md"
    ```

- The nav section titles are translated in `mkdocs.yml` (`nav_translations` of the i18n plugin). When creating a new section, add the corresponding translation.

## Questions

- Community questions and support: Telegram channel [@hashload](https://t.me/hashload).
- Bugs and suggestions for this documentation: [horse-doc repository issues](https://github.com/HashLoad/horse-doc/issues).

--8<-- "includes/abbreviations.md"
