# Personal website

A minimal personal website and notes section built with [Quarto](https://quarto.org/).

## Preview locally

Install Quarto, then run:

```bash
quarto preview
```

For a one-off build:

```bash
quarto render
```

The generated site is written to `_site/` and is intentionally excluded from Git.

## Add a note

Create a Markdown file in `blog/posts/`, for example `blog/posts/my-note.qmd`:

```markdown
---
title: "A short title"
date: 2026-12-07
categories: [notes]
---

Your text goes here.
```

It will appear automatically on the Notes page.

## Publish with GitHub Pages

Create a GitHub repository named `EliaStocco.github.io`, push this directory to it, and enable a Quarto/GitHub Actions deployment. The [Quarto GitHub Pages guide](https://quarto.org/docs/publishing/github-pages.html) has the current deployment steps.
