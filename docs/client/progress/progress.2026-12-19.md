# Client Progress — 2026-12-19

## #399 공개 카테고리 트리 글 수 표시

- Issue: pyo-sh/pyosh-blog-fe#399
- PR: pyo-sh/pyosh-blog-fe#407
- 상태: 머지 완료

### 작업 내용

- 공개 사이드바와 전체보기의 개별 카테고리 행에서 `publishedPostCount ?? totalPostCount`가 양수일 때만 기존 오른쪽 count 요소를 렌더링한다.
- 공개 글 수 0의 우선순위를 유지하고, 집계가 0이거나 미제공인 행은 숫자 요소를 제거한다.
- 두 Storybook 화면에서 공개 글 양수·0, 전체 글 양수·0, 집계 미제공 사례를 검증한다. 리뷰 제안을 반영해 숨김 행의 전체 텍스트도 확인한다.

### 검증

- `pnpm compile:types`, `pnpm lint`, `pnpm build` 통과. lint에는 기존 `error-boundary.tsx` 경고 1건이 있다.
- Chrome에서 두 Storybook 스토리의 각 5개 사례와 양수 오른쪽 정렬을 확인했다.
- 전체 Storybook 타입 검사는 기존 게시글 및 에셋 mock 타입 오류로 실패했다. 변경한 스토리의 타입 오류는 발견되지 않았다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 1. 제안을 반영하고 검증 후 머지했다.

## #401 Markdown 표 너비와 열 정렬 수정

- Issue [pyo-sh/pyosh-blog-fe#401](https://github.com/pyo-sh/pyosh-blog-fe/issues/401)
- PR [pyo-sh/pyosh-blog-fe#408](https://github.com/pyo-sh/pyosh-blog-fe/pull/408)
- 상태 머지 완료

### 작업 내용

- plain 및 Shiki Markdown processor가 sanitize 이후 표를 스크롤 래퍼로 감싼다. 표는 기본 표 레이아웃과 전체 너비를 사용하고, 래퍼는 가로 스크롤과 공개 본문의 둥근 외곽선을 담당한다.
- GFM의 `align` 속성에 따라 헤더와 본문 셀의 왼쪽·가운데·오른쪽 정렬을 적용한다.
- `pnpm test:markdown`을 추가하고 정렬 보존과 다중 표를 검증한다. Storybook에서 실제 MarkdownPreview 및 PostContent 컴포넌트를 사용한 브라우저 회귀 테스트를 추가한다.
- Storybook Markdown worker의 문자 참조 모듈을 Next와 동일한 non-DOM 엔트리로 해석하도록 설정한다.

### 검증

- 렌더러 단위 테스트 2개, `pnpm compile:types`, `pnpm lint`, `pnpm build` 통과. 기존 `error-boundary.tsx` lint 경고 1건이 있다.
- Chrome의 800px 본문 및 360px 화면에서 미리보기와 공개 상세 스토리의 play 함수가 통과했다. 짧은 표의 마지막 셀과 표 오른쪽 경계 차이는 0px이고 헤더와 본문 열 정렬이 일치했다.
- 360px 화면에서 각 본문의 스크롤 폭과 화면 폭은 모두 360px이었다. 긴 표의 스크롤 폭은 1685px, 미리보기와 공개 상세 래퍼 너비는 각각 310px과 358px이었다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 0으로 PR #408을 머지했다.
