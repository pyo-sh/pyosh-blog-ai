# Client Progress — 2026-12-21

## #403 에셋 업로드·조회 공개 API 주소와 이미지 URL 해석 일치시키기

- Issue [pyo-sh/pyosh-blog-fe#403](https://github.com/pyo-sh/pyosh-blog-fe/issues/403)
- PR [pyo-sh/pyosh-blog-fe#414](https://github.com/pyo-sh/pyosh-blog-fe/pull/414)
- 상태 머지 완료 (`eff66c2`)

### 작업 내용

- `NEXT_PUBLIC_API_URL` 설정을 공통화했다. 미설정 시 `http://localhost:5500`, 빈 값은 루트 same-origin, `/api`는 프록시 prefix로 사용하며 뒤의 슬래시를 정리한다. API 조회, CSRF, XHR 업로드 및 Markdown 이미지 렌더링에서 같은 값을 사용한다.
- 서버 측 `API_URL` 설정을 분리해 RSC와 미들웨어 요청에 절대 URL을 사용한다. 운영 관리자 인증에는 명시적인 `API_URL` 설정이 필요하다. CSP connect-src는 공개 API 설정을 사용하며 상대 경로는 기존 `'self'`에 포함된다.
- 표시 URL과 저장·복사 canonical `/uploads/...` 간 왕복을 지원하고 외부 이미지 URL을 보존한다. 공개 글 상세·카드·관련 글의 관리 에셋 썸네일은 브라우저에서 직접 로드해 프록시 경로를 사용할 수 있게 했다.
- 이전 복합 PR #413에서 공개 URL 관련 변경을 참고해 새 브랜치에서 구현했다. 첨부 즉시 업로드와 기존 배치 생명주기 변경은 연계 이슈 #404의 범위다.

### 검증

- `pnpm compile:types`, `pnpm lint`, `pnpm build` 및 테스트 TypeScript 검사 통과. 기존 `error-boundary.tsx` lint 경고 1건이 있다.
- `pnpm test:asset-url` 7건과 `pnpm test:markdown` 4건 통과. 미설정, 빈 값, 루트, 분리 origin, trailing slash, 상대·절대 프록시 prefix의 URL 해석과 미들웨어 인증/CSP, CSRF 및 에셋 조회·업로드를 검증했다.
- Chrome Playwright 브라우저 테스트에서 분리 origin, 루트 same-origin 및 `/api` 프록시를 각각 검증했다. 격리 mock API와 브라우저 프록시 route에서 에디터 1장 업로드, 저장 및 재조회, 공개 렌더링, 썸네일 선택 및 디코딩, 에셋 5장 업로드, 성공한 POST 이후 GET 404와 실패한 POST 500을 구분했다. 실제 운영 제보의 요청 정보와 설정은 확보되지 않았다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 1. 운영 관리자 인증의 `API_URL` 명시 조건을 환경 변수 예시에 추가하고 타입 검사, 린트, 빌드를 재검증한 뒤 PR #414를 머지했다.
