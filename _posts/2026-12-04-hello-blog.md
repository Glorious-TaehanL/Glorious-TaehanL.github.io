---
title: 블로그를 시작합니다
date: 2026-12-04 16:30:00 +0900
tags: [blog]
---

GitHub Pages 로 블로그를 열었습니다. 개발하며 배운 것을 여기에 기록합니다.

## 글 쓰는 법

`_posts` 폴더에 `YYYY-MM-DD-영문-제목.md` 파일을 만들고 푸시하면 1~2분 뒤 게시됩니다.

```markdown
---
title: 글 제목
date: 2026-12-04 16:30:00 +0900
tags: [javascript, 회고]
---

첫 문단은 목록 화면의 요약으로 쓰입니다.
```

## 코드 블록

```js
const greet = (name) => `Hello, ${name}!`;
console.log(greet("world"));
```

> 인용문, 표, 이미지 등 일반 마크다운 문법을 그대로 쓸 수 있습니다.
