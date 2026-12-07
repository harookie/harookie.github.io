---
name: publish
description: 개념 학습용 한 페이지 HTML을 notes/에 노트로 추가하고, 빌드를 확인한 뒤 main에 커밋·push해 https://harookie.github.io 에 게시한다.
argument-hint: "[HTML 파일 경로] [제목]"
disable-model-invocation: true
---

# /publish: 개념 노트 게시

사용자가 준 HTML을 `CLAUDE.md`의 "개념 노트 추가 지침"에 맞춰 `notes/<slug>.html`로 넣고, 빌드를 확인한 뒤 `main`에 커밋하고 push한다.
push하면 GitHub Actions가 사이트를 배포한다.

사용자가 `/publish`를 직접 입력한 것을 이 노트 하나의 커밋과 push 요청으로 본다.
다만 아래에서 **멈춘다**고 적은 경우에는 진행하지 말고 사용자에게 묻는다.

인자: `$ARGUMENTS`

## 0. 먼저 읽기

repo 루트의 `CLAUDE.md`를 읽는다. 파일 이름, front matter, HTML 규칙은 그 파일을 따른다.
이 스킬은 그 규칙을 적용해 게시하는 순서만 정한다.

## 1. 원본 HTML 찾기

다음 순서로 찾는다.

1. 인자에 파일 경로가 있으면 그 파일을 쓴다.
2. 없으면 이 대화에서 만든 HTML을 쓴다.
3. 둘 다 없거나 후보가 여러 개면 **멈추고** 어떤 HTML을 게시할지 묻는다.

인자에서 경로가 아닌 나머지 텍스트는 제목으로 쓴다.

## 2. 내용 검토

원본을 **처음부터 끝까지 읽는다**. 이 사이트는 공개되므로, 읽지 않은 내용은 게시하지 않는다.

- 개인정보(이름·이메일·전화번호), API 키·토큰, 사내 URL·내부 시스템 이름이 있으면 **멈추고** 알린다.
- 개념 학습 노트가 아닌 내용(실존 기관·사람을 사칭하는 페이지, 로그인·결제 정보를 받는 폼 등)은 게시하지 않는다.

## 3. 제목과 slug 정하기

- **제목**: 인자로 받은 제목 → 원본의 `<title>` → 첫 `<h1>` 순서로 정한다. 한국어로 짧게 쓴다.
- **slug**: 주제를 나타내는 영어 소문자 kebab-case로 짓는다. 예: `tcp-handshake`
- `notes/<slug>.html`이 이미 있으면 **멈추고** 기존 노트를 갱신할지, 다른 slug로 새로 만들지 묻는다.

## 4. 노트 파일 만들기

원본을 `notes/<slug>.html`로 복사한 뒤, `CLAUDE.md`의 규칙에 맞게 **필요한 부분만** 고친다. 본문 내용은 바꾸지 않는다.

- 맨 앞에 front matter를 넣는다. 원본에 front matter가 있으면 바꾼다.
  ```
  ---
  title: <제목>
  ---
  ```
- `<html lang="ko">`, `<meta charset="utf-8">`, viewport meta가 없으면 넣는다.
- `<title>`을 front matter의 제목과 같게 한다.
- `<body>` 맨 앞에 목록으로 돌아가는 링크가 없으면 넣는다.
  ```html
  <a href="/notes.html">← 개념 노트 목록</a>
  ```
- 이미지 파일이 있으면 `assets/notes/<slug>/`에 두고 절대 경로로 참조한다.

## 5. 빌드 확인

```sh
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"
bundle install --quiet
bundle exec jekyll build
```

다음을 확인한다. 하나라도 어긋나면 고치고, 고칠 수 없으면 **멈춘다**.

- 출력에 `Error`가 없다. Sass deprecation 경고는 무시한다.
- `_site/notes/<slug>.html`이 `<!DOCTYPE html>`로 시작한다.
- `_site/notes.html`에 `/notes/<slug>.html` 링크가 있다.

확인이 끝나면 `_site/`와 `.jekyll-cache/`를 지운다.

## 6. 커밋과 push

1. `git status`로 상태를 본다.
   - 현재 브랜치가 `main`이 아니면 **멈춘다**. 이 사이트는 `main`에 push해야 배포된다.
   - 이 노트와 관계없는 파일이 이미 staged 상태면 **멈춘다**.
2. 이 노트의 파일만 stage한다: `notes/<slug>.html`, 그리고 있다면 `assets/notes/<slug>/`.
   다른 변경 사항은 커밋하지 않고 그대로 둔다.
3. 커밋 메시지는 `notes: add <slug>`(갱신이면 `notes: update <slug>`)로 쓴다.
4. `git pull --rebase origin main`을 한 뒤 `git push origin main`을 한다.
   충돌이 나면 **멈춘다**.

## 7. 배포 확인

1. `gh run list --workflow pages.yml --limit 1`로 방금 push로 시작된 실행을 찾고, `gh run watch <id> --exit-status`로 끝날 때까지 기다린다.
2. 실패하면 `gh run view <id> --log-failed`로 원인을 보고 사용자에게 알린다.
3. 실행이 없으면 Pages가 아직 Actions 배포로 설정되지 않았을 수 있다.
   `gh api repos/harookie/harookie.github.io/pages --jq .build_type`이 `workflow`가 아니면,
   Settings → Pages → Source를 "GitHub Actions"로 바꾸라고 안내한다.

## 8. 보고

다음을 짧게 알린다.

- 게시 주소: `https://harookie.github.io/notes/<slug>.html`
- 제목과 slug
- 원본에서 고친 부분 (front matter 추가, 돌아가기 링크 추가 등)
- 배포 결과 (성공, 실패와 원인, 또는 확인하지 못한 이유)
