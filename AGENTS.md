# 포트폴리오 작업 지침

사용자가 채팅에 `@sync` 또는 `@sync pdf`를 실행 요청으로 보내면 [portfolio-sync 스킬](.agents/skills/portfolio-sync/SKILL.md)을 열어 실행한다.

- `@sync`는 Notion 포트폴리오를 원본으로 `README.md`를 갱신한다.
- `@sync pdf`는 사용자가 공개용으로 지정한 첨부 PDF를 저장소 루트의 `portfolio.pdf`로 게시한다.

두 요청 모두 실제 변경을 짧게 설명하는 커밋 메시지를 작성해 `origin/main`에 푸시하는 작업을 포함한다. 완료 후 반영한 내용과 커밋을 간단히 알려준다.
