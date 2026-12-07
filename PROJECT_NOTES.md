# Project notes

## Purpose

This repository contains Elia Stocco's personal website and occasional blog
notes. The site is intended to support future job applications while remaining
minimal, readable, and easy to evolve.

**Public website:** <https://eliastocco.github.io/>

## Writing and design principles

- Keep all repository content and public website copy in English.
- Prefer a sparse, professional layout over decorative elements.
- Make the homepage immediately answer: who Elia is, what he works on, and how
  to get in touch.
- Keep the CV concise and use the Publications page for research output.
- Prefer concrete software projects and research results to generic skill lists.

## Current structure

- `index.qmd`: homepage and contact details.
- `cv.qmd`: concise CV.
- `publications.qmd`: hand-curated publication list.
- `blog/`: future technical or personal notes.
- `assets/styles.css`: intentionally minimal styling.
- `_quarto.yml`: Quarto site configuration and navigation.

## Local development

Quarto is installed locally and available as `quarto`.

```bash
cd /home/stoccoel/codes/EliaStocco.github.io
quarto preview
```

Use the local URL printed by Quarto to preview changes. To create a one-off
render without starting a preview server, run `quarto render`.

## Publishing

The GitHub repository is <https://github.com/EliaStocco/EliaStocco.github.io>.

- `main` contains editable Quarto source files.
- `gh-pages` contains generated HTML and is served by GitHub Pages.
- Do not edit `gh-pages` directly.
- `_site/` is generated locally and ignored by Git.

After reviewing changes locally, publish them with:

```bash
git add .
git commit -m "Describe the change"
git push
quarto publish gh-pages
```

GitHub Pages may need a few minutes to reflect a new deployment.

## Contact and Git privacy

- The public website contact address is `eliastocco@gmail.com`.
- Do not use a time-limited institutional address as the long-term personal
  website contact.
- This repository is configured to use the GitHub `noreply` address for commit
  metadata, rather than an institutional or personal email address.

## Suggested next steps

1. Refine the CV with accurate dates, roles, and achievements.
2. Add a **Projects** page for fd2bec, QuantumSparse, ML-dipolar, and relevant
   i-PI contributions.
3. Add the website URL to GitHub, LinkedIn, ResearchGate, and Google Scholar.
4. Submit `https://eliastocco.github.io/sitemap.xml` through Google Search
   Console after the website content is stable.
5. Add the first blog note in `blog/posts/` when there is a topic worth
   publishing.
