# Glorious-TaehanL.github.io

https://glorious-taehanl.github.io — a Jekyll blog. Pushing to `main` makes GitHub Pages build and deploy it.

## Writing a post

Add `_posts/YYYY-MM-DD-english-slug.md`. The slug becomes the URL (`/posts/english-slug/`).

```markdown
---
title: Post title
date: 2026-12-04 16:30:00 +0900
tags: [javascript, retrospective]
---

Body (the first paragraph is used as the excerpt in the post list)
```

- A post whose `date` is in the future is not published until a build runs after that time.
- Put images in `assets/img/` and reference them as `![alt](/assets/img/file.png)`.
- Add `published: false` to the front matter to keep a draft offline.
- Add `toc: false` to turn off the table of contents for one post.

## Local preview

```sh
docker run --rm -p 4000:4000 -v "$PWD":/src:ro ruby:3.3 sh -c \
  'gem install --no-document github-pages && cp -r /src /w && cd /w && jekyll serve --host 0.0.0.0'
# http://localhost:4000
```

This builds with the same Jekyll 3.10 that GitHub Pages uses. (Homebrew Ruby 4.0 on this Mac cannot compile the native gems, hence Docker.)

## Layout

The theme is [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/), pulled in with `remote_theme`; layouts and CSS are not in this repo.

| Path | Purpose |
|---|---|
| `_config.yml` | Site title, theme skin (`minimal_mistakes_skin`), sidebar profile |
| `_posts/` | Posts |
| `_pages/` | About, tags, 404 |
| `_data/navigation.yml` | Top menu |
| `assets/img/` | Images for posts |
