# Andrew Schell – Portfolio

Senior Software Engineer · Databases, Data Pipelines, Distributed & GPU Systems

Live site: [datatalking.github.io/Portfolio-datatalking](https://datatalking.github.io/Portfolio-datatalking)

## About

Jekyll portfolio built on the [minimal theme](https://github.com/pages-themes/minimal), hosted via GitHub Pages.
Content is maintained in `index.md`; site config (bio, links) lives in `_config.yml`.

## Structure

```
index.md          — main portfolio page
_config.yml       — site title, bio, nav links
assets/           — resume (.docx), CSS, fonts
images/           — project screenshots and diagrams
pdf/              — PDF resume
projects/         — supplemental HTML project pages
_layouts/         — custom Jekyll layouts
_sass/            — theme overrides
```

## Local Development

```bash
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000`.

## Resume

The source resume is `assets/Andrew_Schell_Resume_112926.docx`. To update the PDF linked from the site,
convert it to PDF and place it at `pdf/resume_2026.pdf`, then update the `description` link in `_config.yml`.
