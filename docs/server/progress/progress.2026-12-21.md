# Server Progress — 2026-12-21

## Issue #129 — 에셋 업로드 파일 수 제한 오류 수정

- [Issue #129](https://github.com/pyo-sh/pyosh-blog-be/issues/129)
- [PR #133](https://github.com/pyo-sh/pyosh-blog-be/pull/133) 머지 완료

### 작업 내용

- `@fastify/multipart` 9.4.0의 `filesLimit` 이벤트와 `request.parts()` iterator에서 발생하는 `FilesLimitError` 예외를 확인했다.
- 요청당 최대 파일 수 5개를 플러그인 상수로 공유하고 업로드 라우트와 OpenAPI 설명에 반영했다.
- 파일 수 제한 예외를 기존 `HttpError.payloadTooLarge`로 변환해 413과 최대 5개 안내를 반환한다.
- 유효한 PNG 1개와 5개 업로드 성공, 6개 요청의 413 응답, 업로드 서비스와 파일 저장 서비스 미호출, DB 에셋 및 저장 파일 미생성을 검증했다.
- 파일당 10MB 초과 응답의 413 스키마와 오류 메시지를 검증했다.

### 검증

- `pnpm test` — 19 files / 329 tests 통과
- `pnpm compile:types`
- 변경된 소스 ESLint 및 변경 파일 Prettier 검사 통과
- Codex 리뷰 1차 — Critical 0건, Warning 0건, Suggestion 0건
