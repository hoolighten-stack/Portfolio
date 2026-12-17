---
name: portfolio-sync
description: Sync the Notion portfolio to README.md with @sync, or publish a user-designated PDF to the Portfolio repository with @sync pdf. Both commands include committing and pushing the requested file changes.
---

# 포트폴리오 동기화

## `@sync` — Notion에서 README로

Notion의 [포트폴리오](https://app.notion.com/p/4395bf17845a81b4a2c9f76f098010a9?pvs=204)를 편집 원본으로 사용한다. 반영 대상은 `hoolighten-stack/Portfolio` 저장소 루트의 `README.md`다. `@sync`는 반영, 커밋, 푸시를 한 번에 요청하는 채팅 문구다.

1. 연결된 Notion 도구로 원본 페이지의 최신 본문을 읽는다. 저장소에서 `README.md`와 `git status --short --branch`를 확인한다. Notion 본문을 읽을 수 없거나 일부가 누락되었다면 `README.md`를 수정하기 전에 빠진 범위를 확인한다.
2. 두 문서를 섹션별로 비교한다. Notion의 변경을 반영하면서 `README.md`에 따로 있는 편집과 링크를 보존한다. 같은 부분에 양쪽 수정이 겹쳐 어느 쪽을 남겨야 할지 판단할 수 없으면 해당 부분만 사용자에게 확인한다.
3. 본문을 일반 Markdown으로 변환한다. Notion 페이지 제목 `포트폴리오`는 페이지 제목으로 두고, 본문 첫머리의 이름과 직무 소개를 `README.md`의 최상위 제목으로 쓴다. `작성 메모` 토글은 기존 `README.md` 형식에 맞춰 HTML 주석으로 옮긴다. 날짜 자리표시자와 실제 링크를 구분하고, Notion에서만 열리는 첨부나 삽입 요소는 원본에 없는 내용으로 대체하지 않는다. 옮기지 못한 요소가 있으면 알려준다.
4. 커밋·푸시를 포함하는 요청이면 저장소의 `origin`이 `hoolighten-stack/Portfolio`인지 확인하고 `origin/main`을 가져온다. 원격에 새 커밋이 있고 로컬 `main`을 안전하게 빠른 병합할 수 있으면 먼저 반영한다. 다른 브랜치의 작업이나 이번 동기화와 관계없는 커밋을 `origin/main`에 올리지 않는다.
5. 변경이 있으면 `README.md`를 수정하고 `git diff --check`와 `git diff -- README.md`로 확인한다. 변경이 없으면 빈 커밋을 만들지 않고 `변경 없음`으로 보고한다. 이미 이번 동기화에서 만든 미푸시 커밋이 있으면 해당 커밋을 확인해 푸시를 마친다.
6. `@sync`이거나 사용자가 커밋·푸시를 요청했다면 이번 `README.md` 변경만 커밋하고 `origin/main`에 푸시한다. 메시지는 실제 변경을 한 줄로 짧게 쓴다. 예를 들어 경력 요약과 검증 결과를 보강했다면 `경력 요약 및 검증 결과 보강`을 사용한다. 원격에 반영된 커밋을 확인하고 바뀐 내용과 커밋 ID를 간단히 알려준다.

## `@sync pdf` — 공개용 PDF 게시

1. 요청에 첨부되었거나 사용자가 지정한 PDF를 사용한다. 여러 파일이 있어 어느 것을 올릴지 알 수 없거나 파일을 읽을 수 없으면 해당 파일을 지정해 달라고 한다. 회사 Codex 대화 내보내기나 사내 자료가 작업 참고용이면 그것을 게시용 파일로 사용하지 않는다. 공개용으로 지정된 파일에서 비공개로 보이는 내용이 확인되면 해당 내용을 짚고 게시 범위를 확인한다.
2. 저장소의 `origin`이 `hoolighten-stack/Portfolio`인지 확인하고 `origin/main`을 가져온다. 원격에 새 커밋이 있고 로컬 `main`을 안전하게 빠른 병합할 수 있으면 먼저 반영한다. 다른 브랜치의 작업이나 이번 게시와 관계없는 커밋을 `origin/main`에 올리지 않는다.
3. 읽을 수 있는 PDF인지 확인하고 원본 파일을 저장소 루트의 `portfolio.pdf`에 복사한다. 기존 파일과 바이트가 같으면 빈 커밋을 만들지 않는다. 기존 파일에 다른 미커밋 편집이 있으면 덮어쓰기 전에 확인한다.
4. `portfolio.pdf` 변경만 커밋한다. 한 줄짜리 메시지로 `포트폴리오 PDF 추가` 또는 `포트폴리오 PDF 갱신`처럼 실제 작업을 설명한다. `origin/main`에 푸시하고, 원격에 반영된 커밋을 확인한 뒤 공개 PDF 링크와 커밋 ID를 알려준다.
