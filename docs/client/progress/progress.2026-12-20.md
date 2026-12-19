# Client Progress — 2026-12-20

## #405 공개 글 상세의 제목 아래에 목록과 같은 글 요약 표시

- Issue [pyo-sh/pyosh-blog-fe#405](https://github.com/pyo-sh/pyosh-blog-fe/issues/405)
- PR [pyo-sh/pyosh-blog-fe#411](https://github.com/pyo-sh/pyosh-blog-fe/pull/411)
- 상태 머지 완료

### 작업 내용

- 공개 글 상세 제목 아래에 `post.summary`를 표시하고 값이 없거나 공백뿐이면 해당 문단과 여백을 생략했다.
- 검색 및 공유 메타데이터에는 기존 `getPostDescription`의 description → summary → 본문 추출 순서를 적용한다.
- `pnpm test:post-summary`로 목록과 카드 렌더링, 실제 Next.js 프로덕션 상세 응답의 화면 문단과 document.head의 description, Open Graph, Twitter 설명을 검사한다. DOM 파싱에 개발 의존성 linkedom을 사용한다.

### 검증

- `pnpm compile:types`, `pnpm lint`, `pnpm build` 통과. 기존 error-boundary.tsx lint 경고 1건이 있다.
- 요약과 검색엔진 설명이 다른 경우, 요약만 있는 경우, 검색엔진 설명만 있는 경우, 둘 다 빈 경우의 회귀 테스트가 모두 통과했다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 0으로 PR #411을 머지했다.

## #406 공개 글 상세 사이드바의 중복 목차 제목 제거

- Issue [pyo-sh/pyosh-blog-fe#406](https://github.com/pyo-sh/pyosh-blog-fe/issues/406)
- PR [pyo-sh/pyosh-blog-fe#410](https://github.com/pyo-sh/pyosh-blog-fe/pull/410)
- 상태 머지 완료

### 작업 내용

- `PublicSidebarContent`에서 목차를 감싸는 `SidebarSection`의 `title` 속성을 제거했다. 데스크톱 사이드바와 모바일 메뉴는 공통 컴포넌트를 사용한다.
- `TocSection`의 제목, 아이콘, 접기·펼치기, 헤딩 이동 및 접근성 속성과 바깥쪽 섹션 구분선을 유지했다.

### 검증

- `pnpm compile:types`, `pnpm lint`, `pnpm build` 통과. 기존 `error-boundary.tsx` lint 경고 1건이 있다.
- Chrome에서 기존 Storybook Desktop과 Mobile Panel 스토리의 제목 1개, 아이콘, 구분선, 접기·펼치기 및 헤딩 이동을 확인했다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 0으로 PR #410을 머지했다.
