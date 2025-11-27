# Rejwan | Research & Engineering — Academic-Style Jekyll Site

This repository is an **extended AcademicPages-style Jekyll site** tailored for an academic portfolio. It's designed to be simple to deploy on **GitHub Pages**.

## What you'll find
- Home, About, Research, Projects, Publications, Teaching, CV pages
- `_data/cv.yml` containing an editable academic CV structure
- `_data/publications.yml` with a publications list you can edit
- Assets (images) folder with placeholders
- Instructions below to deploy

## Deploy quickly
1. Create a GitHub repo named `REPLACE_WITH_YOUR_GITHUB_USERNAME.github.io` (e.g., `rejwanuddin.github.io`).
2. Upload all files from this repo to the repository root (or push via git).
3. In the repo Settings → Pages, set Branch = `main` (or `master`) and folder = `/ (root)`.
4. After a minute, your site will be available at `https://REPLACE_WITH_YOUR_GITHUB_USERNAME.github.io`.

## Notes about publications
This site uses a simple YAML-based publications list (`_data/publications.yml`) to avoid requiring plugins. For automated BibTeX import or advanced citation rendering, I can add a GitHub Actions build using `jekyll-scholar` — tell me if you want that.

## Customize
- Edit `_config.yml` (`url`, `email`, `github_username`)
- Replace placeholder images in `assets/images/`
- Edit `_data/cv.yml` and `_data/publications.yml` to add your real entries

If you want me to auto-import your Google Scholar publications or format a BibTeX file into `_data/publications.yml`, provide your Google Scholar ID or a BibTeX file and I will convert it for you.
