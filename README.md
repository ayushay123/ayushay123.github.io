# ayushay123.github.io

Personal blog, built with [Jekyll](https://jekyllrb.com/) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, started from [Chirpy Starter](https://github.com/cotes2020/chirpy-starter). Deployed to GitHub Pages by `.github/workflows/pages-deploy.yml` on every push to `main`.

Live site: <https://ayushay123.github.io>

## Writing a post

Create `_posts/YYYY-MM-DD-title.md`:

```markdown
---
title: My post title
date: 2026-12-07 12:00:00 +0000
categories: [Category, Subcategory]
tags: [tag1, tag2]
---

Post content in Markdown.
```

## Running locally

```shell
bundle install
bundle exec jekyll s
```

Then open <http://127.0.0.1:4000>.
