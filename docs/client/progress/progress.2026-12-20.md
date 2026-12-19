# Client Progress — 2026-12-20

## #402 높이가 다른 이미지가 섞인 글에서 편집기와 미리보기 스크롤 위치 동기화

- Issue [pyo-sh/pyosh-blog-fe#402](https://github.com/pyo-sh/pyosh-blog-fe/issues/402)
- PR [pyo-sh/pyosh-blog-fe#412](https://github.com/pyo-sh/pyosh-blog-fe/pull/412)
- 상태 머지 완료

### 작업 내용

- 공유 Markdown 렌더러에서 미리보기의 제목, 문단, 표, 코드 블록에 원본 시작 행을 제공한다. Shiki와 표 래퍼 변환 전후에도 연결을 유지한다.
- CodeMirror의 `lineBlockAt`과 문서 패딩을 활용해 인접한 블록 사이 스크롤 위치를 보간한다. 미리보기 좌표를 캐시하고 이미지 로드, 크기 변화, Worker 렌더링 및 편집기 레이아웃 변경을 반영한다.
- Worker 요청 ID 및 원본 문자열을 확인해 현재 편집 문서와 일치하는 기준점을 사용한다. 분할 화면에서만 동기화 구독을 생성하고 수동 읽기 중에는 편집기 스크롤 전까지 위치를 유지한다.

### 검증

- `pnpm compile:types`, `pnpm lint`, `pnpm build` 통과. 기존 `error-boundary.tsx` lint 경고 1건이 있다.
- `pnpm test:markdown` 4건 통과. 공개 렌더링 결과, 표 및 코드 블록의 시작 행, 동결된 옵션을 공유하는 동시 렌더링을 검사했다.
- `PLAYWRIGHT_CHANNEL=chrome pnpm test:scroll-sync` 2건 통과. 실제 PostForm 분할 화면에서 이미지 직후의 제목, 지연 이미지 로드, 좁은 폭 긴 줄, 역방향·경계 스크롤, 수동 프리뷰 위치, 탭 재진입, 제목 없는 글, 지연 Worker 응답, 짧은 글을 검증했다. 500개 문단의 연속 스크롤에서 블록 좌표 재측정 0회를 확인했다.
- Codex 리뷰 Critical 0, Warning 0, Suggestion 1. 렌더 호출별 VFile data 객체를 복사해 공유 옵션 변경을 방지하는 제안을 반영하고 재검증 후 PR #412를 머지했다.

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
