# Client Progress Index

> Client(Next.js) 진행 상황 요약

## 📅 타임라인

| 날짜       | 주요 작업                            | 상태 |
| ---------- | ------------------------------------ | ---- |
| 2026-12-31 | [#416 게시글 편집 세션과 첨부 업로드](progress/progress.2026-12-31.md) | ✅   |
| 2026-12-21 | #403 에셋 업로드·조회 공개 API와 표시 URL 일치 - 공개 API 설정과 내부 절대 URL을 공통화하고 canonical 경로·프록시 호환을 보정했으며 URL 매트릭스 7건과 Chrome 3가지 환경을 검증하고 Codex suggestion 1건 반영 후 PR #414 머지 | ✅   |
| 2026-12-20 | #402 편집기와 미리보기 스크롤 동기화 - Markdown 원본 행과 CodeMirror 블록 높이 기반 보간 및 좌표 캐시를 적용하고 Worker 버전·이미지 로드·탭 전환을 Chromium에서 검증했으며 Codex 리뷰 suggestion 1건 반영 후 PR #412 머지 | ✅   |
| 2026-12-20 | #405 공개 글 상세 제목 아래에 글 요약 표시 - summary가 공백뿐이면 문단을 생략하고 목록·카드 및 메타데이터의 4가지 입력 조합을 회귀 테스트로 검증했으며 Codex 리뷰 clean 후 PR #411 머지 | ✅   |
| 2026-12-20 | #406 공개 글 상세 사이드바의 중복 목차 제목 제거 - 공통 SidebarSection의 중복 title 속성을 제거하고 Chrome 데스크톱·모바일 검증 및 Codex 리뷰 clean 후 PR #410 머지 | ✅   |
| 2026-12-19 | #401 Markdown 표 너비와 열 정렬 수정 - 공유 렌더러의 sanitize 이후 스크롤 래퍼를 추가하고 native table 레이아웃 및 GFM 정렬을 적용했으며 렌더러 단위 테스트와 Chrome 데스크톱/모바일 검증, Codex 리뷰 clean 후 PR #408 머지 | ✅   |
| 2026-12-19 | #399 공개 카테고리 트리 글 수 표시 - 양수일 때만 오른쪽에 표시하고 Storybook으로 다섯 집계 사례를 검증했으며 Codex 리뷰 suggestion 1건 반영 후 PR #407 머지 | ✅   |
| 2026-05-10 | #381 Admin 에셋 카테고리와 썸네일 선택 UX - 에셋 카테고리/별명 API 계약을 클라이언트에 연결하고 업로드 큐 메타데이터, 에셋 목록 필터/검색/배지, 상세 편집, 카테고리 관리, 일괄 카테고리 변경, 썸네일 picker 현재 글 우선 탐색을 추가했으며 자동 리뷰 clean 후 PR #391 머지 | ✅   |
| 2026-05-10 | #380 Admin middleware 관리자 세션 검증 강화 - `/manage` middleware가 `/auth/me`의 200 status만 보지 않고 `type: "admin"` 응답만 허용하도록 바꾸고 non-admin/unavailable 상태를 reason query로 login에 fail closed 처리했으며 자동 리뷰 clean 후 PR #390 머지 | ✅   |
| 2026-05-05 | #379 검색엔진 노출 토글 및 noindex 메타 처리 - Post `searchIndexable` 필드를 form/list/preview/public metadata/sitemap 계약에 연결하고 private 글에서는 토글을 비활성화하되 저장 의도를 보존했으며 자동 리뷰 warning 2라운드(sitemap contract)를 반영해 PR #389 머지 | ✅   |
| 2026-05-05 | #378 Admin 글 수정 페이지 초기 데이터 서버 주입 - edit route를 동적 Server Component로 전환해 `sessionId` cookie로 Admin 상세를 서버에서 no-store fetch하고 `PostFormValues` 초기값을 바로 전달했으며 리뷰 suggestion 1건(public API import)을 반영한 뒤 PR #388 머지 | ✅   |
| 2026-05-05 | #377 Public 서버 fetch 및 cache 정책 최적화 - `serverFetch` 기본 `no-store`를 유지하면서 `publicServerFetch`와 공개 revalidate 정책 상수를 추가하고 공개 글/카테고리/태그/통계/RSS/sitemap fetch에 시간 기반 revalidate를 적용했으며 자동 리뷰 clean 후 PR #387 머지 | ✅   |
| 2026-05-05 | #376 Client 데이터 로딩 및 query key 정책 표준화 - public/admin namespace가 분리된 entity query key factory를 추가하고 관리자 글/카테고리/에셋/댓글/방명록/dashboard 및 public 글/태그 key를 공유 factory로 교체했으며 태그 제안 `/tags` 조회를 입력 상호작용 이후로 지연한 뒤 자동 리뷰 clean 후 PR #386 머지 | ✅   |
| 2026-05-04 | #375 Admin 인증 경계에서 클라이언트 민감 상태 정리 - shared cleanup registry를 추가해 React Query cache와 CSRF token promise 정리를 공통화하고 login render, admin 401/403 redirect, XHR upload auth failure, logout 성공 흐름에 연결한 뒤 자동 리뷰 warning 2건을 반영해 PR #385 머지 | ✅   |
| 2026-05-04 | #374 Admin 로그아웃 시 클라이언트 민감 캐시 정리 - 로그아웃 성공 후 React Query cache와 CSRF token promise를 명시적으로 정리하고 자동 리뷰 clean 후 PR #384 머지 | ✅   |
| 2026-05-03 | #373 Admin 영역 Link 자동 프리패치 정책 정리 - admin shell/navigation, dashboard, 글/댓글 목록, preview, admin error action Link에 `prefetch={false}`를 적용하고 자동 리뷰 suggestion 1건을 반영한 뒤 PR #383 머지 | ✅   |
| 2026-05-03 | #372 Admin 휴지통 탭 삭제 글 전용 조회 - 클라이언트가 `deletedState=deleted`를 사용하도록 전환하고 Storybook/MSW의 `includeDeleted=true` 의미를 실제 API와 맞춘 뒤 자동 리뷰 clean 후 PR #382 머지 | ✅   |
| 2026-04-29 | #370 홈에서 글 상세 이동 성능 개선 - 코드블록 없는 글은 Shiki를 로드하지 않는 plain Markdown processor를 사용하고 code node가 있을 때만 제한된 언어 세트의 lazy Shiki processor를 초기화하도록 바꾼 뒤 자동 리뷰 warning 2건을 반영해 PR #371 머지 | ✅   |
| 2026-04-29 | #368 강력 새로고침 시 sidebar 아이콘 0x0 및 폰트 지연 적용 개선 - 정적 Iconify 사용처를 offline 렌더링으로 전환하고 sidebar 아이콘 크기와 NanumSquareNeo 핵심 weight preload를 보정한 뒤 자동 리뷰 clean 후 PR #369 머지 | ✅   |
| 2026-04-29 | #365 NanumSquareNeo Windows 렌더링 개선 - variable WOFF2 단일 파일을 static weight WOFF2 파일로 교체하고 500/600 weight alias까지 등록한 뒤 자동 리뷰 clean 후 PR #366 머지 | ✅   |
| 2026-04-29 | #363 블로그 타이포그래피 폰트 마이그레이션 - `Gothic A1` Google Fonts import를 제거하고 자체 호스팅 `NanumSquareNeo`/`MaruBuri` 토큰을 적용했으며 리뷰 suggestion으로 CSP Google font allowlist까지 정리한 뒤 PR #364 머지 | ✅   |
| 2026-04-29 | #360 관리자 카테고리 일괄 삭제 액션 - `DELETE /categories/bulk` 클라이언트 API와 선택 모드 삭제 버튼/확인 모달을 추가하고 자동 리뷰 clean 후 PR #362 머지 | ✅   |
| 2026-04-29 | #359 관리자 카테고리 배치 편집 3-depth 하위 노드 이동 시 중간 노드가 사라지는 문제 - `removeCategory()` 재귀 복귀 대입을 제거하고 자동 리뷰 clean 후 PR #361 머지 | ✅   |
| 2026-04-27 | #352 public category tree view 분리 - sidebar와 `/categories` renderer를 분리하고 공유 로직만 lib로 추출했으며 `/categories` Storybook을 추가한 뒤 PR #356 생성 | ✅   |
| 2026-04-26 | #352 public category tree spacing/icon 후속 보정 - sidebar와 `/categories` toggle slot을 다시 키우고 row spacing과 overview child indent를 wireframe 기준으로 복구한 뒤 PR #355 머지 | ✅   |
| 2026-04-26 | #352 public category tree 정렬/고정 count column 후속 보정 - sidebar와 `/categories` row를 중앙 정렬 기준으로 다시 맞추고 overview count를 고정 right column으로 정렬한 뒤 자동 리뷰 suggestion 1건(hover color inheritance)을 반영해 PR #354 머지 | ✅   |
| 2026-04-26 | #352 Sidebar 카테고리 UI 재디자인 보정 - sidebar leaf indicator slot/spacing과 overview typography를 wireframe 기준으로 다시 맞추고 nested overview toggle 회귀를 자동 리뷰 warning 1건 반영 후 PR #353 머지 | ✅   |
| 2026-04-26 | #348 `/categories` 페이지 재디자인 - wireframe 기준 compact tree archive, stat strip, overview 전용 group/leaf 구조를 구현하고 자동 리뷰 warning 1건(숨겨진 link tab order)을 보정한 뒤 PR #351 머지 | ✅   |
| 2026-04-26 | #349 사이드바 카테고리 트리 leaf 아이템 circle indicator 추가 - public sidebar에서 부모 카테고리는 chevron toggle을 유지하고 leaf 카테고리는 `solar:record-linear` circle marker + direct link row로 구분한 뒤 PR #350 머지 | ✅   |
| 2026-04-26 | #346 Public 카테고리 내비게이션 UI 정리 - sidebar category label 밀도를 낮추고 leaf marker를 추가했으며 `/categories` overview를 compact list 스타일로 정리하고 category empty state shadow를 제거한 뒤 PR #347 머지 | ✅   |
| 2026-04-26 | #344 Categories/Tags 헤더 디자인 통일 및 categories 목록/퍼블릭 사이드바 UI 개선 - `/categories`·`/categories/[slug]`·`/tags` 헤더를 shared archive title system으로 통일하고 categories overview item을 card형으로 재구성하며 desktop public sidebar 폭을 `240px`로 보정한 뒤 PR #345 머지 | ✅   |
| 2026-04-26 | #342 카테고리 전체보기 500 오류 수정 - server route가 client export를 호출하지 않도록 category count helper를 분리하고 public sidebar divider 위치를 보정한 뒤 PR #343 머지 | ✅   |
| 2026-04-26 | #340 Public sidebar 카테고리 섹션 정리 및 active path auto-expand - 카테고리 섹션 제목/전체보기 액션을 정리하고 category/post 현재 경로만 자동 expand되도록 tree seed를 분리한 뒤 자동 리뷰 warning 1건 보정 후 PR #341 머지 | ✅   |
| 2026-04-26 | #337 public 비밀글 안내 문구 한글화 - legacy 영어/한국어 secret mask를 모두 인식하고 public 표시 문구를 `비공개입니다.` 로 통일한 뒤 PR #339 머지 | ✅   |
| 2026-04-26 | #336 public 사이드바 모바일 헤더 겹침 및 데스크톱 border-right 정렬 수정 - 모바일 패널을 헤더 높이 아래로 오프셋하고 데스크톱 sidebar spacing을 `border-right + padding` 구조로 재정렬한 뒤 PR #338 머지 | ✅   |
| 2026-04-25 | #334 Guestbook create type should allow missing guest email - `CreateGuestbookGuestBody.guestEmail`을 optional로 전환하고 PR #335 머지 | ✅   |
| 2026-04-25 | #332 카테고리 관리 모달 한글 IME 조합 끊김 수정 - shared modal 포커스 복원을 실제 close 전환으로 제한하고 PR #333 머지 | ✅   |
| 2026-04-25 | #328 Category 이름 한글 IME 입력 회귀 수정 - ref 기반 IME-safe hook으로 카테고리/태그 입력을 정리하고 PR #331 머지 | ✅   |
| 2026-04-25 | #329 Public post list item 링크 구조 정리 - overlay anchor를 제거하고 `Link`가 실제 item view를 감싸도록 바꾼 뒤 PR #330 머지 | ✅   |
| 2026-04-25 | #326 Category/Tag 한글 slug 라우트 404 + Category 입력 한글 IME 분해 버그 수정 - shared slug 정규화 유틸 도입, category/tag route param 정규화, category name NFC 입력 보정 후 PR #327 머지 | ✅   |
| 2026-04-25 | #324 휴지통/관리자 화면에서 카테고리 NULL 글 표시 및 복원 UX 정리 - 관리자 post 타입 nullable 전환, orphan 글 `(카테고리 없음)` 표시, 복원 전 카테고리 재지정 모달 추가, public 상세 nullable guard 정리 후 PR #325 머지 | ✅   |
| 2026-04-24 | #313 Preview 배포 인덱싱 차단 및 sitemap/robots SEO 점검 - non-production `X-Robots-Tag` 헤더를 middleware에 추가하고, 운영 도메인/비-Vercel production 예외를 보정한 뒤 PR #323 머지 | ✅   |
| 2026-04-24 | #312 원격 게시글 이미지 호스트 확장 - `api.pyosh.com`과 GitHub/Notion/Naver 계열 호스트를 `next/image` 허용 목록에 추가하고 wildcard 매칭을 Next semantics에 맞춘 뒤 PR #322 머지 | ✅   |
| 2026-04-24 | #319 헤더에 방명록 네비게이션 링크 추가 - 공개 헤더 액션 영역에 `/guestbook` 링크를 추가하고 PR #321 머지 | ✅   |
| 2026-04-24 | #318 `/categories` 아카이브 페이지 추가 및 사이드바 전체보기 링크 404 prefetch 해소 - PR #320 머지 | ✅   |
| 2026-04-22 | #316 게시글 상세 SSR slug double encoding으로 인한 404 수정 - 원래 slug 우선 조회 + 404 시 decode fallback으로 PR #317 머지 | ✅   |
| 2026-04-20 | #314 발행된 게시글 상세 페이지 404 및 slug 무결성 문제 - 댓글 preload 실패가 전체 `notFound()`로 전파되지 않도록 완화하고 PR #315 머지 | ✅   |
| 2026-04-18 | #310 Client API 경로에서 `/api` prefix 제거 - client API helper, middleware auth 체크, Storybook/MSW 경로를 루트 기준으로 정렬하고 PR #311 머지 | ✅   |
| 2026-04-10 | #299 Dev asset URL normalization and CSP split - `/uploads/...` 표시용 정규화, post/editor/asset copy canonical 경로 유지, dev CSP 허용 분리, 자동 리뷰 5라운드 반영 후 PR #304 머지 | ✅   |
| 2026-04-10 | #298 Category empty state must keep management controls - 카테고리 empty state에서도 관리 toolbar를 유지하고, 자동 리뷰 suggestion을 반영해 빈 상태에서는 일괄 선택/배치 편집 액션을 숨긴 뒤 PR #303 머지 | ✅   |
| 2026-04-10 | #297 Admin routes must not render public header - 전역 provider에서 public `Header`를 제거해 `/manage`에서는 admin shell만 렌더링되도록 정리하고 PR #302 머지 | ✅   |
| 2026-04-10 | #295 Public shell height and spacing - public 레이아웃을 `min-h-screen` flex column으로 재구성해 짧은 페이지에서도 footer가 viewport 하단에 고정되도록 하고 자동 리뷰 2라운드 반영 후 PR #300 머지 | ✅   |
| 2026-04-10 | #296 Admin login screen simplification - `/manage/login`을 단색 배경의 중앙 정렬 로그인 폼으로 단순화하고 PR #301 머지 | ✅   |
| 2026-04-07 | #289 Admin auth client username 계약 전환 - admin login 응답 unwrap과 admin current-user 타입을 서버 shape에 맞추고, 사용자명 입력 UX를 정리한 뒤 자동 리뷰 2라운드 반영 후 PR #294 머지 | ✅   |
| 2026-04-07 | #287 Admin 방명록 hide/restore HTTP method 불일치 수정 - guestbook patch helper를 분리해 hide/restore 단건/벌크 요청을 `PATCH`로 정리하고 PR #291 머지 | ✅   |
| 2026-04-06 | #286 Admin 로그아웃 CSRF 계약 불일치 수정 - `logout()`을 CSRF-aware mutation helper로 전환해 PR #290 머지 | ✅   |
| 2026-04-04 | #281 Admin 댓글 상태 전환 UI를 실제 API와 연결 - 상세 모달 상태 칩을 hide/restore/delete API와 연결, 관리자 댓글 목록/dashboard 최근 댓글 동기화, 자동 리뷰 4라운드 반영 후 PR #285 머지 | ✅   |
| 2026-03-29 | #260 PostListItem 디자인 리뉴얼 - 와이어프레임 `post-item` 구조, 모바일 썸네일, category shimmer, pin float, Solar 메타 아이콘 적용 후 PR #261 머지 | ✅   |
| 2026-03-28 | #205 글 관리 인라인 토글 + 영구 삭제 (F-21c) - 수정일 컬럼/미리보기 Storybook 정리, server pinned-count endpoint 연동, 자동 리뷰 4라운드 반영 후 PR #259 머지 | ✅   |
| 2026-03-28 | #209 댓글 작성/삭제 액션 + secret reveal token 복원 흐름 - 게스트 이메일 제거 유지, reveal token 기반 secret 복원, legacy recovery/접근성 리뷰 반영, PR #255 머지 | ✅   |
| 2026-03-28 | #254 Admin 댓글 hidden 복원 UI 연동 + Modal 접근성 보완 - `hidden -> active` restore UI 연결, shared `Modal` accessible name 전달, PR #258 머지 | ✅   |
| 2026-03-28 | #210 Sitemap + RSS + robots.txt (F-30b) - Next.js `sitemap.xml`/`rss.xml`/`robots.txt`, `/api/posts/slugs` fetch 추가, PR #256 머지 | ✅   |
| 2026-03-28 | #208 댓글 삭제 + 벌크 선택/삭제 (F-28b) - 단일/벌크 삭제/복원 모달, 페이지 간 선택 유지, 리뷰 5라운드 반영, 후속 server/client 이슈 분리 후 PR #250 머지 | ✅   |
| 2026-03-28 | #207 에셋 갤러리/관리 (F-27) - 관리자 에셋 그리드/선택/상세 모달/삭제/URL 복사, 포스트 에디터 picker 통합, preview error state reset, PR #252 머지 | ✅   |
| 2026-03-28 | #204 카테고리 배치 편집 + 일괄 선택 (F-24b) - dnd-kit 배치 편집, moved/new-parent 변경 추적, 배치 저장/취소, 일괄 숨김/표시, 리뷰 3라운드 및 `main` 병합 충돌 정리, PR #253 머지 | ✅   |
| 2026-03-28 | #206 카테고리 CRUD 모달 (F-25) - 전용 삭제 모달, move/trash 액션 payload, 빈 이름 비활성화, Storybook story, PR #251 머지 | ✅   |
| 2026-03-28 | #202 이미지 삽입 + 프리뷰 모드 (F-22b) - pending image placeholder/upload-on-save, split/editor/modal preview, scroll sync, 자동 리뷰 6라운드 반영, PR #249 머지 | ✅   |
| 2026-03-28 | #201 SEO 동적 메타데이터 + canonical (F-30a) - shared SEO util, public route metadata, admin noindex, review 3라운드 반영, PR #248 머지 | ✅   |
| 2026-03-28 | #203 글 관리 벌크 작업 + 미리보기 (F-21b) - bulk visibility payload 연결, preview `contentModifiedAt` 설정/제거 컨트롤, PR #247 머지 | ✅   |
| 2026-03-28 | #196 댓글 표시 개선 (F-27/F-28b) - paginated comment fetch/meta, locked/disabled 상태, guest secret 복원, delete fallback/hydration fix, PR #242 머지 | ✅   |
| 2026-03-28 | #200 글 메타데이터 편집 (F-20) - PostForm 메타 필드 확장(summary/description/comment status/thumbnail/tag/category), 공개 post card/detail 반영, JSON-LD/TOC 충돌 정리, PR #245 머지 | ✅   |
| 2026-03-28 | #199 구조화 데이터 (JSON-LD) - `WebSite`/`SearchAction`/`BlogPosting`/`BreadcrumbList` 삽입, 리뷰 수정 2라운드, PR #246 머지 | ✅   |
| 2026-03-28 | #197 목차 (TOC) (F-16) - 글 상세 사이드바 TOC, markdown heading anchor slug, Storybook story PR #244 머지 | ✅   |
| 2026-03-28 | #198 조회수 기록 PR #241 머지 | ✅   |
| 2026-03-28 | #194 인기 글 (7일/30일) (F-06) - 사이드바 인기글 7일/30일 토글, top 5 SSR 프리패치, `/popular` 호환 리다이렉트, Storybook story PR #243 머지 | ✅   |
| 2026-03-28 | #195 카테고리별 글 목록 (F-03) - CategoryNav 제거, breadcrumb 헤더, category entity 유틸 추출, Storybook story PR #240 머지 | ✅   |
| 2026-03-28 | #189 CodeMirror 기반 마크다운 에디터 안정화 - controlled sync/undo/history 회귀, toolbar multi-line/inline formatting, label wiring, language bundle 축소 PR #237 머지 | ✅   |
| 2026-03-27 | #193 댓글 관리 테이블 + 필터 + 상세 모달 (F-28a) - Admin 댓글 테이블/필터/상세 모달/스레드 뷰, 단건 삭제 복구, thread API 계약 정합화 PR #238 머지 | ✅   |
| 2026-03-27 | #190 카테고리 트리 표시 (F-24a) - 재귀 렌더링, 접기/펼치기, 숨김 필터, 글 개수 표시 PR #236 머지 | ✅   |
| 2026-03-27 | #191 에셋 업로드 (F-26) - XHR 진행률, 드래그 피드백, magic bytes 검증, Cache-Control PR #235 머지 | ✅   |
| 2026-03-27 | #186 글 관리 테이블 + 필터 + 정렬 (F-21a) - PostTable/PostFilters/BulkActions 위젯, ConfirmDialog/ToggleSwitch 공유 컴포넌트, optimistic 토글, 3단계 정렬 PR #234 머지 | ✅   |
| 2026-03-27 | #183 포스트 상세 마크다운 렌더링 개선 (F-06) - GFM, 코드 블록 복사/언어 헤더(CodeBlockEnhancer), 관련 글 섹션, SSR 코드 블록 시각 폴백 PR #229 머지 | ✅   |
| 2026-03-27 | #187 관리자 대시보드 리팩터링 - dashboard-home 분리(StatsSection/PostStatusSection/RecentCommentsSection), formatNumber 공유 유틸, deleteError onMutate 클리어, totalPosts 활용 PR #233 머지 | ✅   |
| 2026-03-27 | #185 Public 사이드바 레이아웃 (F-39) - 2컬럼 레이아웃, SlideInPanel, StickySidebarWrapper, 햄버거 포커스 반환(WCAG 2.4.3), SSR 페치 graceful degradation PR #232 머지 | ✅   |
| 2026-03-27 | #188 클라이언트 에러 수집 (F-35c) - ErrorBoundary + 라우트 자동 리셋, API 에러 구조화 로깅(4xx warn/5xx error), unhandledrejection 핸들러 PR #230 머지 | ✅   |
| 2026-03-27 | #181 검색 (F-11) - 6개 필터 드롭다운, highlightText 유틸, SearchResultItem (하이라이팅+댓글발췌), 헤더 SearchBar UX 개선, SEARCH_FILTERS const PR #231 머지 | ✅   |
| 2026-03-27 | #182 태그별 글 목록 (F-05) - PostListItem 통일(tags+categories), Pagination 조건 제거(F-01·F-03·F-05), Storybook story PR #228 머지 | ✅   |
| 2026-03-27 | #184 Favicon / Web Manifest (F-32) - SVG favicon 추가(다크/라이트), manifest.webmanifest 전환, theme-color 분리, msapplication 제거 PR #227 머지 | ✅   |
| 2026-03-27 | #174 CSP 미들웨어 (F-34c) - nonce 기반 CSP-Report-Only 헤더, strict-dynamic, object-src none, matcher 확장 PR #225 머지 | ✅   |
| 2026-03-27 | #180 Storybook 환경 구성 (F-38) - Storybook 10 + MSW 2, QueryClient useState factory, tsconfig.storybook.json, 스토리 22개 PR #226 머지 | ✅   |
| 2026-03-27 | #179 Footer 콘텐츠 - 저작권 문구 추가, GitHub 프로필 URL 수정, (public) route group으로 Admin 페이지 숨김 PR #224 머지 | ✅   |
| 2026-03-27 | #178 Client 환경 변수 설정 - serverFetch/clientFetch API URL 분리 (INTERNAL_API_URL/PUBLIC_API_URL), .env.local.example 주석 추가 PR #223 머지 | ✅   |
| 2026-03-27 | #221 Design token 동기화 - theme.css/typography.css figma_tokens.json 동기화 (tertiary→info, quaternary 삭제, warning/overlay/special 추가, 색상 값 8개 수정, text-ui-* 추가) PR #222 머지 | ✅   |
| 2026-03-27 | #176 반응형 레이아웃 (F-18) - Tailwind v4 브레이크포인트, 모바일 사이드바 오버레이(focus trap), 반응형 페이지네이션, max-width 정규화 PR #220 머지 | ✅   |
| 2026-03-27 | #175 관리자 로그인 (F-19) - /manage 경로 이전, username 인증, 사이드바 로그아웃 버튼 PR #219 머지 | ✅   |
| 2026-03-27 | #169 로딩/빈 상태 (F-13) - Skeleton/Spinner/EmptyState 공유 컴포넌트, 로컬 스켈레톤 7개 제거, 버튼 Spinner 피드백 PR #217 머지 | ✅   |
| 2026-03-27 | #171 Toast 알림 (F-14) - sonner 도입, getErrorMessage 공유 유틸 추출, 7개 파일 Toast 마이그레이션 PR #216 머지 | ✅   |
| 2026-03-27 | #177 다크 모드 (F-17) - transition-theme 완성, aria-label, cookie Secure/MaxAge PR #218 머지 | ✅   |
| 2026-03-27 | #173 에러 페이지 (F-12) - ErrorContent 공통 컴포넌트, Public/Admin 에러 경계, 403 인터셉터 PR #215 머지 | ✅   |
| 2026-03-27 | #172 맨 위로 버튼 (F-15) - ScrollToTop 컴포넌트, 5개 페이지 적용 PR #214 머지 | ✅   |
| 2026-03-27 | #170 방명록 페이지 (F-09) - 상대 시간, flat 구조, 스크롤, 비밀글 PR #213 머지 | ✅   |
| 2026-03-27 | #168 태그 목록 - PostListItem 배지 + TagCloud feature PR #212 머지 | ✅   |
| 2026-03-27 | #167 홈 글 목록 (리스트형 + 고정 글 + 페이지네이션) PR #211 머지 | ✅   |
| 2026-03-15 | #63 SEO 메타데이터 + Open Graph PR #166 머지 | ✅   |
| 2026-03-15 | #69 조회수 기록 hook + ViewCounter PR #164 머지 | ✅   |
| 2026-03-14 | #48 공개 방명록 페이지 PR #165 머지 | ✅   |
| 2026-03-14 | #37 카테고리별 글 목록 페이지 PR #163 머지 | ✅   |
| 2026-03-14 | #70 Admin 댓글 관리 페이지 PR #162 머지 | ✅   |
| 2026-03-14 | #53 Admin 글 작성/수정 페이지 PR #161 머지 | ✅   |
| 2026-03-14 | #61 인기 글 페이지 기간 필터 PR #160 머지 | ✅   |
| 2026-03-14 | #64 헤더 검색바 PR #157 머지 | ✅   |
| 2026-03-14 | #60 에셋 라이브러리 feature + 페이지 PR #159 머지 | ✅   |
| 2026-03-14 | #68 Admin 방명록 관리 페이지 PR #158 머지 | ✅   |
| 2026-03-14 | #55 댓글 섹션 feature PR #155 머지 | ✅   |
| 2026-03-14 | #57 카테고리 관리 feature + 페이지 PR #156 머지 | ✅   |
| 2026-03-14 | #59 태그 목록/태그별 글 목록 페이지 PR #154 머지 | ✅   |
| 2026-03-14 | #67 헤더 네비게이션 업데이트 PR #152 머지 | ✅   |
| 2026-03-14 | #36 홈 페이지 SSR PR #153 머지, #66 검색 결과 페이지 SSR PR #151 머지, #65 Admin 댓글/방명록 API functions PR #150 머지, #62 Category Admin API functions PR #148 머지, #58 Asset entity types + API PR #149 머지, #54 마크다운 에디터 + 프리뷰 feature PR #147 머지, #56 PopularPost API PR #146 머지, #52 Comment entity types + API PR #145 머지, #40 Dashboard 인증 미들웨어 PR #144 머지, #51 Guestbook entity types + API PR #142 머지, #49 Tag entity types + API PR #143 머지, #41 Admin 로그인 페이지 PR #141 머지, #35 마크다운 타이포그래피 스타일링 PR #140 머지, #39 글 상세 페이지 SSR PR #139 머지, #33 PostCard PR #138 머지, #43 Admin 대시보드 페이지 PR #136 머지, #45 Admin 글 목록 페이지 PR #137 머지, #44 Admin Post API functions PR #135 머지, #28 CategoryNav 위젯 PR #134 머지, #27 글로벌 loading/error/not-found 페이지 PR #133 머지, #26 Public Post API functions PR #131 머지, #32 Pagination 공통 컴포넌트 PR #128 머지, #30 PostContent + PostNavigation PR #132 머지 | ✅   |
| 2026-03-09 | #24 PR #127 리뷰 코멘트 대응 (processor 모듈화, sanitizeSchema 코멘트), #29 Category entity PR #129 머지 | ✅   |
| 2026-03-08 | #24 마크다운 렌더링 유틸리티 (shiki), #29 Category entity 타입 + API, #30 PostContent + PostNavigation 컴포넌트 | ✅   |
| 2026-03-07 | #25 Post entity - PostNavigation 타입 추가 | ✅   |
| 2026-03-06 | #46 Admin 레이아웃 (사이드바), #50 Post CRUD API, #42 Stat entity, #31 마크다운 렌더링 의존성 설치, #23 PaginatedResponse meta.total 수정 | ✅   |
| 2026-03-04 | #34 CSRF 토큰 유틸리티 + mutation helper, #38 Auth entity types + API | ✅   |
| 2026-02-23 | #4 API 클라이언트 설정 (fetch wrapper + TanStack Query) | ✅   |
| 2026-02-06 | 기술 스택 분석 & Phase 0 (보안 패치) | ✅   |
| 2026-02-07 | ESLint 9 & Phase A (TailwindCSS v4)  | ✅   |
| 2026-02-08 | Phase D, E (Component 경계 & 테마)   | ✅   |
| 2026-02-09 | FSD 마이그레이션 & Emotion 제거 완성 | ✅   |

## 🔗 상세 문서

- [progress.2026-12-21.md](./progress/progress.2026-12-21.md) - #403 공개 API·에셋 URL 정합성 PR #414 머지
- [progress.2026-12-20.md](./progress/progress.2026-12-20.md) - #402 편집기·미리보기 스크롤 동기화 PR #412 머지
- [progress.2026-12-20.md](./progress/progress.2026-12-20.md) - #405 공개 글 상세 요약 표시 PR #411 머지
- [progress.2026-12-20.md](./progress/progress.2026-12-20.md) - #406 사이드바 중복 목차 제목 제거 PR #410 머지
- [progress.2026-12-19.md](./progress/progress.2026-12-19.md) - #399 공개 카테고리 글 수 표시 PR #407, #401 Markdown 표 레이아웃 PR #408 머지

- [progress.2026-05-10.md](./progress/progress.2026-05-10.md) - #381 Admin 에셋 카테고리와 썸네일 선택 UX, PR #391 머지
- [progress.2026-05-10.md](./progress/progress.2026-05-10.md) - #380 Admin middleware 관리자 세션 검증 강화, PR #390 머지
- [progress.2026-05-05.md](./progress/progress.2026-05-05.md) - #376 Client 데이터 로딩 및 query key 정책 표준화, PR #386 머지
- [progress.2026-05-04.md](./progress/progress.2026-05-04.md) - #375 Admin 인증 경계에서 클라이언트 민감 상태 정리, PR #385 머지
- [progress.2026-05-04.md](./progress/progress.2026-05-04.md) - #374 Admin 로그아웃 시 클라이언트 민감 캐시 정리, PR #384 머지
- [progress.2026-05-03.md](./progress/progress.2026-05-03.md) - #373 Admin 영역 Link 자동 프리패치 정책 정리, PR #383 머지
- [progress.2026-05-03.md](./progress/progress.2026-05-03.md) - #372 Admin 휴지통 탭 삭제 글 전용 조회 적용, PR #382 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #370 홈에서 글 상세 이동 성능 개선, PR #371 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #368 sidebar icon SSR/offline 렌더링 및 UI font preload 보정, PR #369 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #365 NanumSquareNeo Windows 렌더링 개선, PR #366 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #363 블로그 타이포그래피 폰트 마이그레이션, PR #364 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #360 관리자 카테고리 일괄 삭제 액션, PR #362 머지
- [progress.2026-04-29.md](./progress/progress.2026-04-29.md) - #359 관리자 카테고리 배치 편집 3-depth 하위 노드 이동 시 중간 노드 누락 수정, PR #361 머지
- [progress.2026-04-27.md](./progress/progress.2026-04-27.md) - #352 public category tree view 분리 및 `/categories` Storybook 추가, PR #356 생성
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #352 public category tree spacing/icon 후속 보정, PR #355 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #352 public category tree 정렬/고정 count column 후속 보정, PR #354 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #352 Sidebar 카테고리 UI 재디자인 보정, PR #353 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #348 `/categories` 페이지 재디자인, PR #351 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #349 사이드바 카테고리 트리 leaf 아이템 circle indicator 추가, PR #350 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #346 Public 카테고리 내비게이션 UI 정리, PR #347 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #344 Categories/Tags 헤더 디자인 통일 및 categories 목록/퍼블릭 사이드바 UI 개선, PR #345 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #342 카테고리 전체보기 500 오류 수정 및 sidebar divider 위치 조정, PR #343 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #340 Public sidebar 카테고리 섹션 정리 및 active path auto-expand, PR #341 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #336 public 사이드바 모바일 헤더 겹침 및 데스크톱 border-right 정렬 수정 PR #338 머지
- [progress.2026-04-25.md](./progress/progress.2026-04-25.md) - #334 Guestbook create type should allow missing guest email PR #335 머지
- [progress.2026-04-25.md](./progress/progress.2026-04-25.md) - #328 Category 이름 한글 IME 입력 회귀 수정 PR #331 머지
- [progress.2026-04-25.md](./progress/progress.2026-04-25.md) - #329 Public post list item 링크 구조 정리 PR #330 머지
- [progress.2026-04-25.md](./progress/progress.2026-04-25.md) - #324 휴지통/관리자 화면에서 카테고리 NULL 글 표시 및 복원 UX 정리 PR #325 머지
- [progress.2026-04-24.md](./progress/progress.2026-04-24.md) - #313 Preview 배포 인덱싱 차단 및 sitemap/robots SEO 점검 PR #323 머지
- [progress.2026-04-24.md](./progress/progress.2026-04-24.md) - #312 원격 게시글 이미지 호스트 확장 PR #322 머지
- [progress.2026-04-24.md](./progress/progress.2026-04-24.md) - #319 헤더에 방명록 네비게이션 링크 추가 PR #321 머지
- [progress.2026-04-24.md](./progress/progress.2026-04-24.md) - #318 `/categories` 아카이브 페이지 추가 및 사이드바 전체보기 링크 404 prefetch 해소 PR #320 머지
- [progress.2026-04-26.md](./progress/progress.2026-04-26.md) - #337 public 비밀글 안내 문구 한글화, PR #339 머지
- [progress.2026-04-22.md](./progress/progress.2026-04-22.md) - #316 게시글 상세 SSR slug double encoding 404 수정, PR #317 머지
- [progress.2026-04-20.md](./progress/progress.2026-04-20.md) - #314 발행된 게시글 상세 페이지 404 및 slug 무결성 문제 1차 완화, PR #315 머지
- [progress.2026-04-10.md](./progress/progress.2026-04-10.md) - #299 Dev asset URL normalization and CSP split PR #304 머지
- [progress.2026-04-10.md](./progress/progress.2026-04-10.md) - #298 Category empty state must keep management controls PR #303 머지
- [progress.2026-04-10.md](./progress/progress.2026-04-10.md) - #297 Admin routes must not render public header PR #302 머지
- [progress.2026-04-10.md](./progress/progress.2026-04-10.md) - #296 Admin login screen simplification PR #301 머지
- [progress.2026-04-07.md](./progress/progress.2026-04-07.md) - #289 Admin auth client username 계약 전환 PR #294 머지
- [progress.2026-04-07.md](./progress/progress.2026-04-07.md) - #287 Admin 방명록 hide/restore HTTP method 불일치 수정 PR #291 머지
- [progress.2026-04-06.md](./progress/progress.2026-04-06.md) - #286 Admin 로그아웃 CSRF 계약 불일치 수정 PR #290 머지
- [progress.2026-04-04.md](./progress/progress.2026-04-04.md) - #281 Admin 댓글 상태 전환 UI를 실제 API와 연결 PR #285 머지
- [progress.2026-03-29.md](./progress/progress.2026-03-29.md) - #260 PostListItem 디자인 리뉴얼 PR #261 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #205 글 관리 인라인 토글 + 영구 삭제 (F-21c) PR #259 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #209 댓글 작성/삭제 액션 + secret reveal token 복원 흐름 PR #255 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #254 Admin 댓글 hidden 복원 UI 연동 + Modal 접근성 보완 PR #258 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #210 Sitemap + RSS + robots.txt PR #256 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #208 댓글 삭제 + 벌크 선택/삭제 PR #250 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #207 에셋 갤러리/관리 PR #252 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #204 카테고리 배치 편집 + 일괄 선택 PR #253 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #206 카테고리 CRUD 모달 PR #251 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #202 이미지 삽입 + 프리뷰 모드 PR #249 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #201 SEO 동적 메타데이터 + canonical PR #248 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #203 글 관리 벌크 작업 + 미리보기 PR #247 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #196 댓글 표시 개선 PR #242 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #200 글 메타데이터 편집 PR #245 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #199 구조화 데이터 (JSON-LD) PR #246 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #197 목차 (TOC) PR #244 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #198 조회수 기록 PR #241 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #194 인기 글 (7일/30일) PR #243 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #195 카테고리별 글 목록 PR #240 머지
- [progress.2026-03-28.md](./progress/progress.2026-03-28.md) - #189 CodeMirror 기반 마크다운 에디터 안정화 PR #237 머지
- [progress.2026-03-27.md](./progress/progress.2026-03-27.md) - #193 댓글 관리 테이블 + 필터 + 상세 모달 PR #238 머지
- [progress.2026-03-27.md](./progress/progress.2026-03-27.md) - #186 글 관리 테이블+필터+정렬 PR #234 머지, #185 Public 사이드바 레이아웃 PR #232 머지, #188 클라이언트 에러 수집 PR #230 머지, #182 태그별 글 목록 PR #228 머지, #174 CSP 미들웨어 PR #225 머지, #179 Footer 콘텐츠 PR #224 머지, #178 Client 환경 변수 설정 PR #223 머지, #221 Design token 동기화 PR #222 머지, #175 관리자 로그인 /manage 경로 이전 PR #219 머지, #169 로딩/빈 상태 Skeleton/Spinner/EmptyState PR #217 머지, #168 태그 목록 PostListItem 배지 + TagCloud feature PR #212 머지
- [progress.2026-03-15.md](./progress/progress.2026-03-15.md) - #63 SEO 메타데이터 + Open Graph PR #166 머지
- [progress.2026-03-15.md](./progress/progress.2026-03-15.md) - #69 조회수 기록 hook + ViewCounter PR #164 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #48 공개 방명록 페이지 PR #165 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #37 카테고리별 글 목록 페이지 PR #163 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #70 Admin 댓글 관리 페이지 PR #162 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #53 Admin 글 작성/수정 페이지 PR #161 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #61 인기 글 페이지 기간 필터 PR #160 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #64 헤더 검색바 PR #157 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #60 에셋 라이브러리 feature + 페이지 PR #159 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #68 Admin 방명록 관리 페이지 PR #158 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #55 댓글 섹션 feature PR #155 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #57 카테고리 관리 feature + 페이지 PR #156 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #59 태그 목록/태그별 글 목록 페이지 PR #154 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #67 헤더 네비게이션 업데이트 PR #152 머지
- [progress.2026-03-14.md](./progress/progress.2026-03-14.md) - #36 홈 페이지 SSR PR #153 머지, #66 검색 결과 페이지 SSR PR #151 머지, #65 Admin 댓글/방명록 API functions PR #150 머지, #62 Category Admin API functions PR #148 머지, #58 Asset entity types + API PR #149 머지, #54 마크다운 에디터 + 프리뷰 feature PR #147 머지, #56 PopularPost API PR #146 머지, #52 Comment entity types + API PR #145 머지, #40 Dashboard 인증 미들웨어 PR #144 머지, #51 Guestbook entity types + API PR #142 머지, #49 Tag entity types + API PR #143 머지, #41 Admin 로그인 페이지 PR #141 머지, #35 마크다운 타이포그래피 스타일링 PR #140 머지, #39 글 상세 페이지 SSR PR #139 머지, #33 PostCard PR #138 머지, #43 Admin 대시보드 페이지 PR #136 머지, #45 Admin 글 목록 페이지 PR #137 머지, #44 Admin Post API functions PR #135 머지, #28 CategoryNav 위젯 PR #134 머지, #27 글로벌 loading/error/not-found 페이지 PR #133 머지, #26 Public Post API functions PR #131 머지, #32 Pagination 공통 컴포넌트 PR #128 머지, #30 PostContent + PostNavigation PR #132 머지
- [progress.2026-03-09.md](./progress/progress.2026-03-09.md) - #24 PR #127 리뷰 코멘트 대응, #29 Category entity PR #129 머지
- [progress.2026-03-08.md](./progress/progress.2026-03-08.md) - #24 마크다운 렌더링 유틸리티 (shiki), #29 Category entity 타입 + API, #30 PostContent + PostNavigation 컴포넌트
- [progress.2026-03-07.md](./progress/progress.2026-03-07.md) - #25 Post entity - PostNavigation 타입 추가
- [progress.2026-03-06.md](./progress/progress.2026-03-06.md) - #46 Admin 레이아웃 (사이드바), #50 Post CRUD API, #42 Stat entity, #31 마크다운 렌더링 의존성 설치, #23 PaginatedResponse meta.total 수정
- [progress.2026-03-04.md](./progress/progress.2026-03-04.md) - #34 CSRF 토큰 유틸리티 + mutation helper, #38 Auth entity types + API
- [progress.2026-02-23.md](./progress/progress.2026-02-23.md) - #4 API 클라이언트 설정
- [progress.2026-02-06.md](./progress/progress.2026-02-06.md) - 기술 스택 분석 & Phase 0
- [progress.2026-02-07.md](./progress/progress.2026-02-07.md) - ESLint 9 & Phase A
- [progress.2026-02-08.md](./progress/progress.2026-02-08.md) - Phase D & E
- [progress.2026-02-09.md](./progress/progress.2026-02-09.md) - FSD 완성

## 📊 최종 성과

### 기술 스택 전환

- **Pages Router → App Router** 완료
- **Emotion → TailwindCSS v4** 완료
- **ESLint 8 → ESLint 9 Flat Config** 완료
- **TypeScript 4.9 → 5.9** 완료

### 보안 & 품질

- **취약점**: 20개 → 2개 (90% 감소)
- **"use client"**: 20+개 → 8개 (최소화)
- **타입 오류**: 4개 → 0개

### 구조 개선

- **FSD 구조** 전환 완료
- **레거시 제거**: pages/, styles/, components/ 삭제
- **CSS 통합**: theme.css 중심 구조
