# Multipart 종료 경계 오류와 스트림 소비 시점

## Metadata

- **Date**: 2026-12-22
- **Related Issue**: [#135](https://github.com/pyo-sh/pyosh-blog-be/issues/135), [PR #136](https://github.com/pyo-sh/pyosh-blog-be/pull/136)

## Problem

`@fastify/multipart` 9.4.0은 Busboy의 `Unexpected end of multipart data`를 iterator의 정상 종료(`null`)로 바꾼다. 유효한 파일·metadata 파트가 이미 소비된 경우 종료 경계가 없는 요청도 서비스 호출에 도달할 수 있다.

## Reproduction

단일 버퍼로 본문과 EOF를 함께 주면 cleanup이 파일 스트림을 먼저 destroy해 `ERR_STREAM_PREMATURE_CLOSE`가 발생할 수 있다. 이 경우 기존 400 처리로 차단되므로 iterator의 오류 삼킴이 가려진다.

실제 앱과 MySQL을 사용하는 통합 테스트에서 `Readable.from(async generator)`로 파트를 보낸 뒤 EOF를 지연해 소비 시간을 주면, 영구 업로드가 잘린 마지막 경계에도 201로 저장되는 것을 재현했다. metadata-first에서는 마지막 경계의 종료 `--` 누락, file-first에서는 마지막 metadata 뒤 종료 경계 누락에서 재현됐다.

## Fix

pnpm의 버전별 패치로 iterator에서 Error를 항상 reject하도록 한다. `readUpload`의 기존 오류 변환이 400을 반환하므로 별도의 본문 전체 버퍼링이나 수동 경계 검색은 필요하지 않다. 임시 요청의 파트 제한이 먼저 감지되면 기존 413이 우선한다.

multipart 버전을 9.4.0으로 고정하고 `patches/README.md`에 제거 기준을 명시했다. 업그레이드 시 스트림 회귀 테스트와 서비스 미호출·DB 및 파일 미생성 검증을 유지해야 한다.

## Installation

pnpm 9는 pnpm 10이 생성한 패치 해시가 담긴 lockfile을 frozen 모드로 설치하면 `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`로 실패한다. CI, 프로덕션 Dockerfile, 도구 진입점은 모두 pnpm 10.33.0을 사용하도록 맞췄다. Docker의 설치 layer는 package manifest 및 lockfile과 함께 patch 디렉터리를 복사해야 한다.

별도 디렉터리의 clean frozen install과 실제 `node:20-slim` 도구 진입점 실행으로 설치 성공 및 설치된 iterator의 오류 삼킴 분기 제거를 확인했다.

## Validation

- 양 API, metadata/file 순서 두 가지, 잘린 경계 토큰·구분 CRLF 및 파일 파트
- 오류 시 업로드 서비스 미호출, Asset 예약·행·staging 및 최종 파일 미생성
- 정상 경계의 trailing CRLF 유무, quoted boundary 및 경계 토큰의 청크 분할
- 기존 파일 수·크기, metadata 제한 및 완료된 요청의 취소 계약
- 전체 20 files / 364 tests, 타입·린트·프로덕션 컴파일, GitHub CI 통과
