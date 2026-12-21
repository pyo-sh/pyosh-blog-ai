# Server Progress — 2026-12-22

## Issue #135 — multipart 업로드 종료 경계 검증 보강

- [Issue #135](https://github.com/pyo-sh/pyosh-blog-be/issues/135) 종료
- [PR #136](https://github.com/pyo-sh/pyosh-blog-be/pull/136) 머지 완료 (`fca0e54`)

### 변경 내용

- 실제 Fastify/MySQL API에서 업로드 본문을 스트림으로 보내고 EOF를 지연하면, 파일 소비 이후 종료 경계가 잘렸음에도 영구 업로드가 201로 저장되는 문제를 재현했다. 단일 버퍼 전송에서는 파일 스트림 오류가 먼저 발생해 문제가 가려질 수 있었다.
- `@fastify/multipart@9.4.0`의 iterator가 `Unexpected end of multipart data`를 정상 종료로 바꾸던 분기만 pnpm 패치로 제거했다. 기존 `readUpload`의 400 변환이 예약 및 파일 쓰기 전에 실행된다. 버전을 고정하고 패치 제거·업그레이드 검증 기준을 기록했다.
- 양 업로드 엔드포인트와 metadata/file 순서를 조합해 종료 경계 누락, 토큰·CRLF 중간 종료를 검증하고 서비스 미호출, DB 행 및 staging·최종 파일 미생성을 확인했다. 정상 종료 경계의 trailing CRLF 유무와 분할된 경계 토큰도 검증했다. 임시 업로드의 파트 제한이 먼저 감지되는 경우 기존 413을 유지한다.
- 프로덕션 Dockerfile과 `pnpm tool` 진입점을 CI와 동일한 pnpm 10.33.0으로 맞추고 설치 전에 patch 파일을 복사한다. pnpm 9의 패치 해시 형식 차이로 frozen install이 실패하는 경로를 제거했다.
- [Findings 018](../findings/findings.018-multipart-completion.md)에 재현 조건과 설치 검증을 기록했다.

### 검증 및 리뷰

- `pnpm test` — 20 files / 364 tests 통과
- `pnpm compile:types`, `pnpm lint`, 프로덕션 TypeScript 컴파일 및 alias 변환 통과
- pnpm 10.33.0의 별도 clean frozen install 및 실제 `node:20-slim` 컨테이너의 도구 진입점 설치·패치 적용 검증 통과
- 최신 커밋 `02d71bc`의 GitHub PR CI 성공
- Codex 1차 Warning 1건(도구 진입점 pnpm 버전)을 수정하고 2차 Critical 0 / Warning 0 / Suggestion 0으로 병합했다.

## Issue #130 — 글 첨부용 임시 Asset 업로드·보존 상태 및 관리 조회 기반

- [Issue #130](https://github.com/pyo-sh/pyosh-blog-be/issues/130) 종료
- [PR #134](https://github.com/pyo-sh/pyosh-blog-be/pull/134) 머지 완료 (`098f5ad`)

### 구현 및 기술 결정

- 마이그레이션 `0013_asset_retention`은 기존 에셋과 구버전 insert의 기본 상태를 `permanent`로 보존한다. `reserved`, `temporary`, `deleting`, `deleted` 상태와 만료 시각을 추가하고, canonical storageKey 및 관리자 ID·attachmentId 조합에 유일성을 적용했다.
- `POST /assets/upload/temporary`는 관리자 인증·CSRF 보호 하에 단일 파일과 UUID를 검증한다. 최초 정상 완료 시각부터 72시간 TTL을 부여하며 동일한 첨부 요청은 같은 ID·URL·만료 시각을 반환한다. 파일 및 metadata digest를 비교해 key 충돌을 구분하고 `ASSET_UPLOAD_IN_PROGRESS`, `ASSET_UPLOAD_KEY_CONFLICT`, `ASSET_UPLOAD_EXPIRED`를 409 응답으로 제공한다.
- 영구 및 임시 업로드는 DB에 `reserved` 행과 storageKey를 먼저 커밋한 후 행 잠금 하에 파일을 작성한다. 임시 업로드의 예약 생성은 관리자 행 잠금으로 직렬화하며 파일 쓰기 동안에는 에셋 행만 잠근다. 원자적 게시를 위해 저장 키 digest별 숨김 디렉터리의 고유 staging 파일을 사용한다. 파일·디렉터리 sync를 완료해야 상태를 확정하며 기존 저장 위치와 URL을 보존한다. 신규 저장 파일명은 UUID와 검증된 MIME 확장자로 결정한다.
- 관리 조회 및 변경은 `permanent` 행만 대상으로 한다. 수동 삭제는 모든 대상 행을 `deleting`으로 변경하고 파일 제거·동기화 성공 후 일반 에셋 DB 행을 제거하거나 첨부 키를 `deleted`로 보존한다. 실패한 삭제 및 중단된 예약은 storageKey를 통해 #131에서 재처리할 수 있다. 첨부 키의 종결 기록은 만료 후 늦은 재시도를 차단한다.
- 임시 multipart는 파일 1개, 텍스트 metadata 1개, 총 파트 2개로 제한한다. 잘린 metadata와 파일 파트, boundary 누락 및 기존 파일 수·크기 제한을 처리한다. `saxes`로 XML namespace를 검증하고 정적 SVG 요소 허용 목록 및 최대 깊이 128을 적용한다. 업로드 응답에 CSP sandbox를 적용하며 정적 파일의 CORP와 immutable cache 정책을 유지한다.
- `api-spec.md`에 #132의 참조 확정 및 #131의 정리 작업에 공유할 상태·잠금·복구 계약을 기록했다.

### 검증 및 리뷰

- `pnpm test` — 20 files / 360 tests 통과
- `pnpm compile:types`, `pnpm lint`, `pnpm build`, frozen lockfile 검증 통과
- GitHub PR CI 통과 (`7de3f97`)
- 실제 MySQL 마이그레이션, 인증·CSRF/CORS, 동일 키 순차·동시 재시도, 응답 유실·취소, 파일/디렉터리 sync·DB 장애, 정리 실패, 상태별 관리 API 경계를 검증했다.
- Codex 수정 라운드 11회 완료. 마지막 리뷰의 종료 경계 검증 Warning 1건은 사용자 승인에 따라 후속 [#135](https://github.com/pyo-sh/pyosh-blog-be/issues/135)로 등록하고 병합했다. Parser 단독 probe에서 해당 경계 누락의 정상 저장은 재현하지 못했으며 #135에서 실제 API 회귀 검증을 수행한다.

### 후속 작업

- [#132](https://github.com/pyo-sh/pyosh-blog-be/issues/132) 게시글 저장 시 참조 및 영구 확정 트랜잭션
- [#135](https://github.com/pyo-sh/pyosh-blog-be/issues/135) multipart 종료 경계 검증 보강 — PR #136으로 완료 (위 기록 참조)
- [#404](https://github.com/pyo-sh/pyosh-blog-fe/issues/404) 편집기 즉시 첨부 클라이언트, [#131](https://github.com/pyo-sh/pyosh-blog-be/issues/131) 만료 및 장애 정리
- #132 통합 검증 이후 서버 릴리스, 클라이언트 배포, 정리 기능 활성화 순서를 유지한다. #130 병합 시 릴리스를 생성하지 않았다.
