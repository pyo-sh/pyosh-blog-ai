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
