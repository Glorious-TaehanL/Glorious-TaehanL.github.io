# Glorious-TaehanL.github.io

https://glorious-taehanl.github.io — Jekyll 기반 블로그. `main` 에 푸시하면 GitHub Pages 가 자동으로 빌드·배포한다.

## 글 쓰기

`_posts/YYYY-MM-DD-영문-슬러그.md` 파일을 추가한다. 파일명의 슬러그가 주소(`/posts/영문-슬러그/`)가 된다.

```markdown
---
title: 글 제목
date: 2026-12-04 16:30:00 +0900
tags: [javascript, 회고]
---

본문 (첫 문단이 목록의 요약으로 쓰인다)
```

- `date` 가 미래면 그 시각이 지나 다시 빌드될 때까지 게시되지 않는다.
- 이미지는 `assets/img/` 에 넣고 `![설명](/assets/img/파일.png)` 로 쓴다.
- 임시 글은 front matter 에 `published: false` 를 넣는다.

## 로컬 미리보기

```sh
docker run --rm -p 4000:4000 -v "$PWD":/src:ro ruby:3.3 sh -c \
  'gem install --no-document github-pages && cp -r /src /w && cd /w && jekyll serve --host 0.0.0.0'
# http://localhost:4000
```

GitHub Pages 와 같은 Jekyll 3.10 으로 빌드한다. (이 맥의 Homebrew Ruby 4.0 은 네이티브 gem 컴파일이 안 돼 Docker 를 쓴다.)

## 구조

테마는 [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) 를 `remote_theme` 로 쓴다(레이아웃·CSS 는 레포에 없다).

| 경로 | 역할 |
|---|---|
| `_config.yml` | 사이트 제목·설명, 테마 스킨(`minimal_mistakes_skin`), 사이드바 프로필 |
| `_posts/` | 글 |
| `_pages/` | 소개, 태그, 404 |
| `_data/navigation.yml` | 상단 메뉴 |
| `assets/img/` | 글에 넣을 이미지 |

글 하나에서 목차를 끄려면 front matter 에 `toc: false` 를 넣는다.
