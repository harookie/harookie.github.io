# 개념 노트 추가 지침

이 repo는 개인 GitHub Pages 사이트(https://harookie.github.io)다.
Jekyll 4와 [Just the Docs](https://github.com/just-the-docs/just-the-docs) 테마를 쓰고, `main`에 push하면 GitHub Actions(`.github/workflows/pages.yml`)가 빌드해 배포한다.

주 콘텐츠는 Claude로 만든 **개념 학습용 한 페이지 HTML**(이하 노트)이다. 노트를 추가할 때는 아래 규칙을 따른다.

## 1. 파일 위치와 이름

- 노트는 `notes/<slug>.html` 한 파일로 만든다. 하위 폴더는 쓰지 않는다.
  (`_config.yml`의 기본값이 `notes/*.html`에만 적용되므로, 하위 폴더에 두면 테마 레이아웃이 씌워지고 Liquid가 처리된다.)
- `<slug>`는 영어 소문자 kebab-case로 짓는다. 예: `tcp-handshake`, `raft-consensus`, `big-o-notation`
- 같은 이름의 파일이 이미 있는지 먼저 확인한다. 기존 노트를 덮어쓰지 않는다.
- 게시 주소는 `https://harookie.github.io/notes/<slug>.html`이 된다.

## 2. Front matter (필수)

파일 맨 첫 줄, `<!DOCTYPE html>` 앞에 다음 front matter를 둔다.

```
---
title: TCP 3-way 핸드셰이크
---
<!DOCTYPE html>
<html lang="ko">
...
```

- `title`만 적는다. 사이드바, "개념 노트" 목록, 사이트 검색에 이 이름이 보인다. 한국어로 짧게 쓴다.
- `nav_order`는 넣지 않는다. 여러 세션이 따로 노트를 추가하므로 번호가 겹친다. 목록은 제목순으로 정렬된다.
- `layout`, `parent`, `render_with_liquid`는 넣지 않는다. `_config.yml` 기본값이 이미 지정한다.
  (layout 없음, Liquid 처리 안 함, 부모는 "개념 노트")
- front matter가 없으면 파일은 게시되지만 사이드바와 목록, 검색에 나오지 않는다.

## 3. HTML 작성 규칙

- **완결된 단일 파일**로 만든다. CSS와 JS는 `<style>`, `<script>`로 파일 안에 넣는다.
- 외부 CDN은 꼭 필요할 때만 쓴다(예: 수식은 KaTeX, 다이어그램은 Mermaid). 쓸 때는 버전을 고정한 URL을 쓴다.
- 그림은 인라인 SVG를 우선한다. 이미지 파일이 꼭 필요하면 `assets/notes/<slug>/`에 두고 `/assets/notes/<slug>/파일명`처럼 절대 경로로 참조한다.
- `<html lang="ko">`, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`를 넣는다.
- `<title>`은 front matter의 `title`과 같게 한다.
- 모바일에서도 읽을 수 있게 반응형으로 만든다.
- 노트에는 테마 화면이 씌워지지 않으므로, 페이지 맨 위에 목록으로 돌아가는 링크를 넣는다.

  ```html
  <a href="/notes.html">← 개념 노트 목록</a>
  ```

- `{{ }}`, `{% %}`는 그대로 써도 된다. 노트 파일에서는 Liquid가 처리되지 않으므로 `{% raw %}`로 감싸지 않는다.
- 개인정보, 비밀 키, 내부 URL을 넣지 않는다. 이 사이트는 공개된다.

## 4. 건드리지 않는 파일

노트를 추가할 때는 `notes/`(와 필요하면 `assets/notes/<slug>/`)만 바꾼다.
`_config.yml`, `index.md`, `notes.md`, `Gemfile`, `Gemfile.lock`, `.github/`, `CLAUDE.md`는 사용자가 요청할 때만 바꾼다.

## 5. 확인

로컬 Ruby는 Homebrew `ruby@3.4`를 쓴다 (macOS 기본 Ruby 2.6으로는 빌드되지 않는다).

```sh
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"
bundle install            # 처음 한 번
bundle exec jekyll build
```

빌드한 뒤 다음을 확인한다.

- `_site/notes/<slug>.html`이 `<!DOCTYPE html>`로 시작한다 (front matter가 빠지고 원본 그대로 나왔는지).
- `_site/notes.html`에 새 노트 링크가 있다.
- 빌드 중 Sass deprecation 경고가 많이 나오는 것은 테마 쪽 경고이므로 무시한다. `Error`가 있으면 해결한다.

미리보기는 `bundle exec jekyll serve`로 띄우고 http://localhost:4000 에서 본다.

## 6. 커밋

- 노트를 추가하고 게시까지 하는 과정은 `/publish` 스킬에 정리되어 있다. 사용자가 `/publish`를 입력하면 그 순서를 따른다.
  이 스킬은 repo가 아니라 각 호스트의 개인 스킬(`~/.claude/skills/publish/SKILL.md`)로 두어, 어느 폴더에서 시작한 세션에서든 쓸 수 있다.
- 커밋과 push는 사용자가 요청할 때만 한다.
- 커밋 메시지 형식: `notes: add <slug>` (수정이면 `notes: update <slug>`)
- `_site/`, `.jekyll-cache/`는 커밋하지 않는다 (`.gitignore`에 있음).
