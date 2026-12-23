# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal academic website for Jackie S.H. Wong (https://siuheiwo.github.io), built with Quarto. The look and the research-page components follow a friend's site, shinghon.github.io (Quarto Academic template, `cosmo` theme). Earlier versions of this repo were a Jekyll/academicpages site, so anything Jekyll in the git history is obsolete.

## Commands

```bash
python3 make_research.py   # regenerate publications.qmd, media.qmd, working-papers.qmd from papers.json
quarto preview             # live local preview
quarto render              # build the whole site into docs/
```

GitHub Pages serves the committed `docs/` folder from `master` (Settings → Pages → `/docs`). **Changes go live only after you run `quarto render` and commit `docs/`.** Stop any running `quarto preview` before running `quarto render`: both write to `docs/`, and the preview breaks with a blank "Quarto Render Error" page. Google Analytics 4 (`G-RQQ4JB5D1Y`, carried over from the old Jekyll site) is set by `website.google-analytics` in `_quarto.yml`. `.nojekyll` is listed under `project.resources` in `_quarto.yml`, so every render copies it into `docs/`.

## Structure

- `_quarto.yml`: navbar (Book Project, Research ▾ Publications / Working Papers, Media Interviews, Teaching, CV, Travelling), footer and theme. Navbar icons use the academicons extension in `_extensions/`.
- `styles.css`: blue `#2774ae` links, gold `#ffb81c` hovers and buttons, plus the `.pub-entry` / `.btn-pill` / `.pub-collapse` components used on the research and teaching pages.
- `index.qmd`: homepage using the about layout (`trestles`), headshot `images/headshot.jpg` (the full portrait photo at 800×1200, shown as a rounded rectangle 20em wide; `pro_pic.jpg` is the older photo and is no longer used).
- **`papers.json` + `make_research.py`**: the source of truth for publications and working papers. Edit the JSON, then run the script. **Never hand-edit `publications.qmd`, `media.qmd` or `working-papers.qmd`.** `"me"` is bolded, names in `"coauthors"` are linked, and `venue` / `abstract` / `highlights` are trusted HTML. Optional fields `abstract`, `highlights` and `presented` become toggle buttons. Each entry under `links` becomes a gold pill, and an `SSRN` link gets its own style. A `doi` adds Dimensions and Altmetric badges.
- `teaching.qmd`: course entries as hand-written HTML in the same pill style.
- `cv.qmd`: embeds a Google Drive PDF. To update the CV, swap the file ID in both URLs.
- Every page's `aliases:` keep the old Jekyll URLs working (`/research/`, `/book_project/`, `/teaching/2025-fall-*`, etc.). Keep them.
