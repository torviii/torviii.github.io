# torviii.github.io

Personal site and field notes by Vitor Binsfeld, built with Jekyll and designed for GitHub Pages.

## Local setup

1. Install Ruby and Bundler.
2. Run `bundle install`.
3. Run `bundle exec jekyll serve`.
4. Open `http://localhost:4000`.

## Publishing

GitHub Pages publishes this repository at `https://torviii.github.io` when Pages is configured to deploy from the default branch.

## Writing a new article

Create a Markdown file in `_posts` using the format `YYYY-MM-DD-title.md` and include this front matter:

```yaml
---
layout: post
title: "Article title"
description: A short summary.
---
```

