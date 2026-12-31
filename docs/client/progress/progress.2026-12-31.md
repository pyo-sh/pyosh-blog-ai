# Progress: 2026-12-31

## #416 게시글 편집 세션과 첨부 업로드

- CodeMirror 세션에서 첨부 위치와 저장 스냅샷을 관리한다. 업로드 진행 알림은 배치 재검증을 시작하지 않으며, Markdown 문법을 복구하면 첨부가 자동 반영된다.
- 처리 준비 중 취소한 첨부는 전송 슬롯을 반환한다. 오프라인 저장은 편집 잠금을 해제하며 연결 복구 시 재실행되지 않는다. 저장 결과를 확인할 수 없는 경우 목록 확인을 안내한다.
- 첨부 단위 테스트 24개, 마지막 사이클의 Chromium 회귀 테스트 8개, 타입 검사와 프로덕션 빌드를 통과했다. [Codex 최종 리뷰](https://github.com/pyo-sh/pyosh-blog-fe/pull/417#pullrequestreview-6571637693)는 Critical과 Warning이 각각 0건이다.
- 남은 제안은 에셋 선택창의 필터·페이지 변경 시 이전 선택 정리와 긴 편집 세션에서 오래된 첨부 기록의 유지 범위 조정이다.
- [PR #417](https://github.com/pyo-sh/pyosh-blog-fe/pull/417)을 squash 병합했다.
