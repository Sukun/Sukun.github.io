# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal academic website for Dr. Sukun Cheng (polar ocean–ice scientist), built on the **AcademicPages** Jekyll template (a fork of Minimal Mistakes), targeting a GitHub Pages **user site** at `https://Sukun.github.io` (`baseurl: ""`, repo `Sukun/Sukun.github.io`).

`prompt.md` at the repo root is the full build specification: content sources, phased workflow, and approval gates. Read it before making content changes — it records decisions that must not be re-litigated (template choice, GitHub-first build, canonical sources, bilingual structure).

## Build and preview

**There is no working local Jekyll toolchain on this machine** (system Ruby 2.6.10, no `jekyll` gem, no node). Do not run or assume `bundle exec jekyll serve`. Validation happens by pushing to GitHub and checking the GitHub Pages / Actions build and the live site.

- **Do not push to any remote unless the user explicitly asks.**
- Note: there is currently no `.github/workflows/` directory in this repo — when deployment happens, confirm the Pages build source (default pages-build-deployment vs. an Actions workflow) with the user.
- If Docker is available, `docker compose up` serves the site at `localhost:4000` (uses `_config_docker.yml`).

### CV regeneration

The CV exists in two forms: `_pages/cv.md` (markdown, the one edited by hand) and `_data/cv.json` (consumed by the JSON CV layout). After editing `_pages/cv.md`, regenerate the JSON:

```bash
./scripts/update_cv_json.sh   # runs scripts/cv_markdown_to_json.py
```

## Content architecture

Standard AcademicPages collections — one markdown file per item, named `YYYY-MM-DD-slug.md`, with front matter driving rendering:

- `_publications/` — one file per paper (permalink, venue, citation, `paperurl`)
- `_talks/`, `_teaching/`, `_portfolio/` — talks, teaching/supervision, research projects
- `_pages/about.md` — homepage; `_pages/cv.md` — CV page
- `_data/navigation.yml` — header nav order (Publications, Projects, Talks, Teaching, CV, 中文)
- `_config.yml` — site + author sidebar config (profile links, bio, employer)
- `files/` — downloadable PDFs served at `/files/<name>`

### Bilingual structure

English is the primary language. `_pages/zh/` holds Chinese placeholder pages (`about-zh.md`, `cv-zh.md`, `projects-zh.md`, `publications-zh.md`) reached via the `中文` nav link at `/zh/`. These are intentionally "coming soon" scaffolding — do **not** auto-translate English content into them; real Chinese content will be added manually from the user's Chinese CVs.

## Content rules (from prompt.md — mandatory)

- **Canonical source of truth** is the user's local application materials in `../job application/` (notably `CV & publication/source/cv_academic_en.md` for academic framing and `CV & publication/source/resume_industry_en.md` for industry framing; see `CV & publication/README.md`). Google Scholar / LinkedIn are best-effort supplements only — never block on them.
- **Never invent** publications, roles, projects, grants, or dates. Every factual claim must trace to the CV or an explicitly listed source. Rephrasing is fine; fabricating is not.
- **Never publish**: postal address, ID numbers, signature images, private contact details, or anything from the exclusion list in `prompt.md` (`documents/` identity files, `planning/`, `2023申请单位、项目/`, application zips).
- Content changes go module-by-module with user review; treat the user as content owner and pause at the gates defined in `prompt.md`.
