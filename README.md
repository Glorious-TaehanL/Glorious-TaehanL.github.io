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

## Writing a study note

Study notes live in their own collection and show up under the STUDY tab, not in the post list. Add `_study/<topic-folder>/NN-slug.md`; the path becomes the URL (`/study/<topic-folder>/NN-slug/`).

```markdown
---
title: "분산처리 공부 2일차: ..."
short_title: "2일차 · 복제"        # label in the left tree
date: 2026-12-08 21:00:00 +0900
topic: 분산처리                    # top level of the tree; same value groups notes together
order: 2                          # position inside the topic
keywords:                         # chips on the /study/ index page
  - { name: 리더 복제, anchor: leader-replication }
  - 정족수                         # a plain string links to the top of the note
---

## 리더 복제 {#leader-replication}
```

The tree in the left sidebar (topic → note) and the keyword chips on the `/study/` page are built from this front matter, so nothing else needs editing. A keyword's `anchor` must match a `{#id}` on a heading in the note.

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
| `_study/` | Study notes, one folder per topic |
| `_news/`, `_ax/` | Daily AI news, AX docs |
| `_includes/` | Sidebar override and the study tree |
| `_pages/` | Section index pages, about, tags, 404 |
| `_data/navigation.yml` | Top menu |
| `assets/img/` | Images for posts |
