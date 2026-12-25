# Server Progress — 2026-12-25

## Issue #132 — 게시글 저장과 임시 Asset 참조·영구 보존 전환

- [Issue #132](https://github.com/pyo-sh/pyosh-blog-be/issues/132) 종료
- [PR #137](https://github.com/pyo-sh/pyosh-blog-be/pull/137) 머지 완료 (`cd73991`)

### 변경 내용

- `post_asset_tb`에 게시글/에셋 쌍의 유일성과 역방향 인덱스, 양쪽 부모의 삭제 cascade를 추가했다. 글 생성·수정 시 최종 본문과 썸네일의 내부 이미지를 검증하고 참조 차집합과 임시→영구 전환을 게시글 트랜잭션에서 함께 저장한다. 참조 제거는 영구 에셋을 자동 삭제하지 않는다.
- PATCH는 최신 게시글을 잠근 뒤 생략 필드와 명시적 `thumbnailUrl: null`을 병합한다. 에셋 ID 오름차순의 locking read로 상태·소유권·만료·실제 파일을 확인한다. 태그 생성/보정도 같은 트랜잭션에 포함하며 slug/tag current read와 최대 3회 전체 트랜잭션 교착 재시도로 동시 저장을 처리한다. 실패 시 글·태그·참조·영구 전환이 함께 롤백된다.
- remark-parse/GFM AST에서 실제 렌더링되는 이미지와 사용된 각주만 추출한다. 중첩 alt 속 이미지는 참조로 취급하지 않으며 코드·일반 링크·사용되지 않은 정의/각주도 제외한다. 정의 참조 중복은 필드/URL 단위로 제거한다. 원문은 재작성하지 않는다. CommonJS용 native ESM 로딩 브리지를 빌드에 복사한다.
- `/uploads/{storageKey}`와 명시적으로 설정한 `ASSET_PUBLIC_BASES`만 내부 주소로 해석한다. query/hash 비간섭, 인코딩·경로 정규화·traversal·외부 유사 호스트를 검증한다. 프로토콜을 생략한 `//host:80/...` 및 `//host:443/...`는 각 설정 base의 프로토콜로 해석해 기본 포트 정규화로 내부 검증이 생략되지 않게 했다. 썸네일 입력은 DB 한계에 맞춰 trim 후 500자로 제한한다.
- `400 ASSET_REFERENCE_INVALID`와 `409 ASSET_REFERENCE_UNAVAILABLE`의 `invalidReferences[]`를 공통 오류 핸들러와 HTTP serializer에서 보존한다. 필드, 원래 목적지, 사유와 필요한 placeholder ID를 제공한다.
- 모든 상태·비공개·휴지통 글을 재실행 가능한 게시글 단위로 백필한다. 원문/날짜/기존 영구 상태를 변경하지 않으며 민감 URL을 가린 예외 분류 로그와 관계 완전성 검증을 제공한다. `--verify-only`는 단일 검증 결과를 사용하고 수리 실행 뒤에만 추가 검증한다.
- 배포는 빌드 후 구버전 writer를 중단하고 migration→backfill→검증 후 listener를 시작한다. Compose는 DB 준비 상태를 검사하는 `/health/ready`와 `up --wait`로 준비 완료를 확인한다. 실패 시 성공 처리나 이미지 정리를 실행하지 않는다. 운영 안내는 서버 `docs/post-assets.md`에 기록했다.

### 기존 유실 이미지 정책과 예시

- 관리자가 이미 참조 중인 영구 에셋을 삭제하거나 파일이 유실되면 게시글에는 URL 문자열이 남을 수 있다. 파일 조회가 404여도 편집기는 그 문자열을 PATCH에 다시 보낼 수 있다. 에셋 수동 삭제는 관계만 해제하며 글이나 원문을 삭제하지 않는다.
- 기존 본문의 `/uploads/lost.png`를 같은 본문에 유지하며 제목만 바꾸는 요청은 허용한다. 이를 썸네일에 새로 지정하거나 새 글에서 사용하면 409로 거부한다. 기존 유실 썸네일도 동일 필드에서 유지할 수 있다. 동일 storageKey의 정상적인 절대/상대 URL 표기는 같은 기존 참조로 인식한다.
- 실제 미완료 `pending-upload:` 이미지와 만료/타인 소유 임시 에셋에는 과거 참조 예외를 적용하지 않는다. 정상 이미지는 본문과 썸네일 사이에서 자유롭게 재사용한다. 동일 본문의 중복 이미지는 별도 신규 필드로 보지 않으며 관계는 게시글/에셋 한 쌍으로 유지한다.

### 검증 및 리뷰

- 최종 커밋 `a24343a`: `pnpm test` — **23 files / 475 tests 통과**, `pnpm compile:types`, `pnpm lint`, `git diff --check` 통과.
- `docker build --tag pyosh-blog-be:issue-132 .` 통과. Node 20 프로덕션 빌드와 기존 CommonJS 런타임의 Markdown 파서 로딩을 검증했다.
- [최종 PR CI](https://github.com/pyo-sh/pyosh-blog-be/actions/runs/51770060132/job/160045005213) 통과. 실제 MySQL의 교착/롤백, 동시 partial PATCH·공유 임시 이미지·동일 제목 slug 경합, 삭제 claim 재검증, 파일 검사 중 만료, 백필 재실행과 민감 정보 비노출, #130 업로드 통합 회귀를 포함한다.
- 정상 readiness, DB 준비 실패, 백필 실패 시 Compose 대기 결과를 격리 컨테이너로 검증했다. 로컬 전체 검증 중 Docker daemon 종료로 DB 연결이 끊긴 실행은 성공으로 간주하지 않고 복구 후 전체 테스트와 빌드를 다시 통과시켰다.
- 사용자 추가 승인 범위 안에서 수정 사이클을 총 9회 수행했다. [최종 Codex 리뷰](https://github.com/pyo-sh/pyosh-blog-be/pull/137#pullrequestreview-6506663016)는 Critical 0 / Warning 0 / Suggestion 1이다. 변경 없는 PATCH의 Markdown 이중 파싱을 줄이는 선택적 성능 제안은 후속 개선으로 남겼다. 영구 전환 직전 만료 재검사에서의 반복 목록 탐색은 제거했다.

### 배포 및 후속 작업

- 릴리스 전 운영 `ASSET_PUBLIC_BASES=https://api.pyosh.com` 설정과 모든 구버전 writer 중단을 확인한다. #130과 #132를 함께 서버 배포하고 백필·준비 완료를 확인한 뒤 새 클라이언트를 배포한다. 기본 준비 대기 한도는 600초이며 `DEPLOY_WAIT_TIMEOUT`으로 조절한다. 이번 작업에서는 릴리스 발행이나 운영 배포를 실행하지 않았다.
- [client #404](https://github.com/pyo-sh/pyosh-blog-fe/issues/404)는 공통 API 오류 객체에서 `code`와 `invalidReferences`를 유지하고 해당 위치의 재선택/제거를 안내해야 한다. 검토 당시 클라이언트 `ApiResponseError`는 구조화 필드를 버리며 일부 핀 UI는 모든 409를 핀 상한으로 판단하므로 오류 코드 구분이 필요하다. 클라이언트 코드는 이 서버 작업에서 수정하지 않았다.
- [server #131](https://github.com/pyo-sh/pyosh-blog-be/issues/131)의 정리 기능은 신규 클라이언트 검증 뒤 활성화하며 에셋 잠금·삭제 claim·참조 재검사 계약을 지킨다. 백필에서 관계가 없다는 이유만으로 기존 영구 에셋을 삭제하지 않는다.
