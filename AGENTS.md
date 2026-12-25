# AGENTS.md

Shared instructions for every coding agent in this repository (Codex reads this file; Claude Code
reads it through `CLAUDE.md`). Follows the ruttkowa_ai_setup playbook; deviations are listed under
"Exceptions".

Personal website ruttkow.ski: a Jekyll 4.3 site (Liquid, Bootstrap SCSS, kramdown) with blog posts
in `_posts/` and a `projects` collection in `_projects/`, built and deployed to GitHub Pages by
`.github/workflows/jekyll.yml` on every push to `main`. Do not assume anything else.

**This file holds only what every session needs. Everything else is in the Forgejo wiki of
`alex/ruttkow.ski`** (start at its `Home` page). It is the only copy; it never goes into this repo.

## Start of every session

1. Read the wiki page `Owner Decision Log`.
2. `git status`; never commit untracked or unrelated files (for example `.DS_Store`) without asking.
3. Open work: the issues and milestones of `alex/ruttkow.ski` on the playbook's Forgejo instance
   (REST API `/api/v1`, token per command, see the playbook's secrets page).
4. Read the wiki article for the area before coding.

## Standing rules

- Ask, don't assume. Ask as an interview: numbered options, the recommendation first, the
  consequence of each option.
- Commit small, then push to GitHub (`origin`), every time, without asking. Never write a closing
  keyword ("Fix #12") in a commit message unless the push is meant to close the issue.
- Every push to `main` goes live on ruttkow.ski. That is the only environment.
- Forge split: code on GitHub, tracker on Forgejo (see Exceptions). Decisions go in issue comments.
- Knowledge goes into the matching wiki article, not into this file.
- This repo is public: no private hostnames, paths, client data or personal details in committed
  files. Such details belong in the Forgejo wiki.

## Commands

- Ruby: the site builds with Ruby 3.2 locally (`mise exec ruby@3.2.4 -- ...`); Ruby 3.4 fails.
  CI uses Ruby 3.3.
- dev: `bundle exec jekyll serve`
- build: `bundle exec jekyll build`
- **Definition of Done:** `bundle exec jekyll build` is green, and every changed page was opened in
  `jekyll serve` with no broken images or links. After the push, the Pages workflow run is green.

## Architecture

- Layouts in `_layouts/`, partials in `_includes/`, styles in `_sass/` (`base.scss`).
- Projects: one folder per entry in `_projects/<slug>/`, images in `assets/images/projects/<slug>/`,
  listed by `projects.html`, rendered by `_layouts/project.html`. See the wiki page
  `Portfolio Entries`.

## Traps that bite in every area

- Files without front matter are copied into the site as they are; anything that must not be
  published goes into `exclude:` in `_config.yml` (as `AGENTS.md` and `CLAUDE.md` do).
- The heading font has no umlauts; its `@font-face` is limited by `unicode-range` so they fall back.

## Exceptions to the playbook

- **Code on GitHub, tracker on Forgejo.** `origin` is GitHub (Pages deploys from there). Forgejo
  holds a read-only pull mirror of the code (synced hourly) and is used for issues and milestones
  only. Never push to the Forgejo repo.
- **Wiki only on Forgejo, no `wiki/` in the repo** (owner's decision: the GitHub repo is public).
  The Forgejo repo is a mirror, so its wiki git repo rejects pushes; read and write pages through
  the API (`/api/v1/repos/alex/ruttkow.ski/wiki/...`). Create a page with a title in words
  ("Owner Decision Log" gives the URL `Owner-Decision-Log`); a hyphen in the title breaks links.
  Every PATCH must send `title`. `check-project.sh` reports the missing `wiki/index.md` and the
  missing GitHub wiki; both are expected.

## Check the playbook for changes

The shared rules live in the playbook `ruttkowa_ai_setup` and keep changing. This applies here too, although this repository is hosted on GitHub. At the start of every
session, and again now and then in long sessions (at the latest before a new larger task), run
`git -C ~/dev/ruttkowa_ai_setup pull --ff-only && git -C ~/dev/ruttkowa_ai_setup log --oneline -10`
and reread what changed. If the pull fails, work with the local copy and say so.
