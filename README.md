# harookie.github.io

[Just the Docs](https://github.com/just-the-docs/just-the-docs) 테마를 쓰는 Jekyll 사이트.
`main`에 push하면 GitHub Actions(`.github/workflows/pages.yml`)가 빌드해 배포한다.

## 개념 노트 올리기

자세한 규칙은 [CLAUDE.md](CLAUDE.md)에 있다. 노트를 만드는 Claude 세션도 이 파일을 따른다.

1. Claude로 만든 한 페이지짜리 HTML 파일을 `notes/`에 넣는다. (예: `notes/tcp-handshake.html`)
2. 파일 맨 위(`<!DOCTYPE html>` 앞)에 front matter를 붙인다.

   ```
   ---
   title: TCP 3-way 핸드셰이크
   ---
   <!DOCTYPE html>
   ...
   ```

   `title`은 사이드바와 "개념 노트" 목록에 보이는 이름이다. 목록은 제목순으로 정렬된다.
3. 커밋하고 push하면 `https://harookie.github.io/notes/tcp-handshake.html`로 게시된다.

`notes/` 안의 파일은 `_config.yml`의 기본값에 따라 테마 레이아웃 없이 원본 그대로 나가고,
`{{ }}`가 들어간 JavaScript도 Liquid로 처리되지 않는다.
front matter를 빼면 파일은 그대로 게시되지만 사이드바와 목록에는 나오지 않는다.

## 로컬 미리보기

Ruby 3.4가 필요하다 (`brew install ruby@3.4`).

```sh
bundle install
bundle exec jekyll serve
```
