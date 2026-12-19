# Client Progress — 2026-12-20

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
