# F-22: 마크다운 에디터 (편집 + 실시간 프리뷰)

**상태:** DONE
**최종 수정:** 2026-12-31

---

## 1. 개요

관리자 글 작성/수정 페이지의 마크다운 에디터. 현재 textarea를 CodeMirror 6으로 교체하고, 서식 툴바, 이미지 삽입(드래그 앤 드롭, 클립보드, 버튼), 프리뷰 3가지 모드, 스크롤 동기화를 제공한다.

## 2. 배경 및 동기

초기 구현 상태:

- 단순 `<textarea>` 기반 에디터 (monospace, `min-h-[60vh]`)
- Web Worker + 300ms 디바운스 실시간 프리뷰
- unified.js 파이프라인 (remark-parse → remark-rehype → shiki → rehype-sanitize → rehype-stringify)
- 프리뷰는 XL 이상에서만 2컬럼 표시

완료된 개선 사항:

- 줄 번호와 마크다운 구문 하이라이팅
- 서식 툴바와 키보드 단축키
- 에디터 내 이미지 삽입
- 프리뷰 토글/모달
- 에디터-프리뷰 스크롤 동기화

## 3. 목표

- textarea를 CodeMirror 6으로 교체한다
- 15개 서식 버튼의 마크다운 툴바를 제공한다
- 키보드 단축키 (Ctrl+B, I, K)를 지원한다
- 이미지를 드래그 앤 드롭, 클립보드 붙여넣기, 툴바 버튼으로 삽입한다
- 프리뷰 3가지 모드를 지원한다 (에디터+프리뷰, 에디터만, 프리뷰 모달)
- 에디터-프리뷰 스크롤 동기화를 구현한다

## 4. 비목표

- WYSIWYG 편집 (마크다운 직접 편집 유지)
- 자동 저장 (F-23 저장 플로우에서 관리)
- 협업 편집 / 실시간 공동 작업
- 마크다운 린팅/교정
- 에디터 테마 커스터마이징 (다크모드 자동 적용만)

---

## 5. 상세 설계

### 5.1 CodeMirror 6 설정

#### 패키지

```
@codemirror/state
@codemirror/view
@codemirror/commands
@codemirror/lang-markdown
@codemirror/language-data    (코드블록 내 언어 하이라이팅)
@codemirror/search
```

#### 에디터 설정

```typescript
const extensions = [
  markdown({ base: markdownLanguage, codeLanguages: languages }),
  lineNumbers(),
  highlightActiveLineGutter(),
  highlightActiveLine(),
  bracketMatching(),
  closeBrackets(),
  history(),
  indentOnInput(),
  syntaxHighlighting(defaultHighlightStyle),
  keymap.of([
    ...defaultKeymap,
    ...historyKeymap,
    ...searchKeymap,
    ...markdownKeymap,      // 커스텀 마크다운 단축키
  ]),
  EditorView.lineWrapping,  // 줄 바꿈
  darkModeTheme,            // 다크모드 테마 연동
];
```

#### 다크모드 연동

Tailwind CSS v4 디자인 토큰(`bg-background-1`, `text-text-1` 등)에 맞춰 CM6 테마를 생성한다.

```typescript
const darkModeTheme = EditorView.theme({
  '&': {
    backgroundColor: 'var(--color-background-1)',
    color: 'var(--color-text-1)',
  },
  '.cm-gutters': {
    backgroundColor: 'var(--color-background-2)',
    color: 'var(--color-text-4)',
    borderRight: '1px solid var(--color-border-3)',
  },
  '.cm-activeLine': {
    backgroundColor: 'var(--color-background-3)',
  },
  // ...
});
```

### 5.2 마크다운 툴바

#### 버튼 목록

| # | 버튼 | 아이콘 | 마크다운 | 단축키 | 동작 |
|---|---|---|---|---|---|
| 1 | 볼드 | **B** | `**text**` | Ctrl+B | 선택 텍스트 감싸기 |
| 2 | 이탤릭 | *I* | `*text*` | Ctrl+I | 선택 텍스트 감싸기 |
| 3 | 취소선 | ~~S~~ | `~~text~~` | - | 선택 텍스트 감싸기 |
| 4 | H1 | H1 | `# ` | - | 줄 앞에 삽입/토글 |
| 5 | H2 | H2 | `## ` | - | 줄 앞에 삽입/토글 |
| 6 | H3 | H3 | `### ` | - | 줄 앞에 삽입/토글 |
| 7 | 링크 | 🔗 | `[text](url)` | Ctrl+K | 선택 텍스트 → 링크 |
| 8 | 이미지 | 🖼️ | `![alt](url)` | - | 파일 선택 트리거 |
| 9 | 인라인 코드 | `<>` | `` `code` `` | - | 선택 텍스트 감싸기 |
| 10 | 코드블록 | `</>` | ```` ```lang ```` | - | 블록 삽입 |
| 11 | 인용 | `>` | `> ` | - | 줄 앞에 삽입/토글 |
| 12 | 순서 목록 | 1. | `1. ` | - | 줄 앞에 삽입/토글 |
| 13 | 비순서 목록 | - | `- ` | - | 줄 앞에 삽입/토글 |
| 14 | 구분선 | ── | `---` | - | 새 줄에 삽입 |
| 15 | 테이블 | 표 | 템플릿 | - | 기본 테이블 구조 삽입 |

#### 툴바 UI

```
┌─ 툴바 ──────────────────────────────────────────────────────────────────┐
│ [B] [I] [S] │ [H1] [H2] [H3] │ [🔗] [🖼️] │ [<>] [</>] │ [>] [1.] [-] │ [──] [表] │
└─────────────────────────────────────────────────────────────────────────┘
```

- 구분선(`|`)으로 기능 그룹 분리
- 각 버튼에 tooltip (hover 시 기능명 + 단축키 표시)
- 반응형: 모바일에서는 스크롤 또는 접힘 메뉴

#### 서식 명령 구현

```typescript
function wrapSelection(view: EditorView, before: string, after: string) {
  const { from, to } = view.state.selection.main;
  const selected = view.state.sliceDoc(from, to);

  if (selected) {
    // 선택 있음: 감싸기
    view.dispatch({
      changes: { from, to, insert: `${before}${selected}${after}` },
      selection: EditorSelection.range(from + before.length, to + before.length),
    });
  } else {
    // 선택 없음: 빈 마커 삽입 + 커서를 안쪽에 배치
    view.dispatch({
      changes: { from, insert: `${before}${after}` },
      selection: EditorSelection.cursor(from + before.length),
    });
  }
}

function toggleLinePrefix(view: EditorView, prefix: string) {
  const line = view.state.doc.lineAt(view.state.selection.main.from);
  const hasPrefix = line.text.startsWith(prefix);

  if (hasPrefix) {
    // 제거
    view.dispatch({ changes: { from: line.from, to: line.from + prefix.length } });
  } else {
    // 삽입 (기존 다른 헤딩 프리픽스 제거 후)
    const cleaned = line.text.replace(/^#{1,6}\s/, '');
    view.dispatch({ changes: { from: line.from, to: line.to, insert: `${prefix}${cleaned}` } });
  }
}
```

#### 테이블 템플릿

```markdown
| 제목 | 제목 |
|---|---|
| 내용 | 내용 |
```

### 5.3 이미지 삽입

#### 삽입 경로

| 방법 | 트리거 |
|---|---|
| 툴바 이미지 버튼 | 클릭 → 파일 선택 다이얼로그 |
| 드래그 앤 드롭 | 에디터 영역에 이미지 파일 드래그 |
| 클립보드 붙여넣기 | Ctrl+V로 이미지 붙여넣기 |

세 가지 경로 모두 동일한 처리 흐름을 따른다.

#### 파일 검증

- 허용 형식: JPEG, PNG, GIF, WebP, SVG
- 최대 크기: 10MB
- 검증 실패 시 토스트 에러 메시지

#### 편집 세션과 첨부 위치 (#404, #416)

글마다 하나의 `PostEditSession`이 CodeMirror 상태, 본문 첨부 위치, 썸네일과 저장 잠금을 관리한다. 새 첨부는 위젯으로 표시한다. Markdown에 임시 URI나 HTML 주석을 기록하지 않는다. 선택한 설명은 첫 이미지의 alt로 보존하며 같은 위치에 추가한 여러 이미지는 응답 순서와 무관하게 삽입 순서를 유지한다.

기존 `pending-upload:` 이미지와 `pyosh-upload:` 예약 주석은 삭제하거나 파일을 다시 선택해 복구한다. 일반 텍스트와 코드 예제는 제외한다. 링크 안에 렌더링되는 이미지는 복구하고, 이미지 설명에 중첩된 이미지 문법은 별도 대상으로 취급하지 않는다.

#### 첨부 즉시 업로드와 상태 (#404)

파일 선택·붙여넣기·드롭은 동일한 `AttachmentQueue`를 사용한다. 유효한 파일마다 UUID를 만들고 현재 커서에 위젯을 등록한 직후 `POST /assets/upload/temporary`로 전송한다. 요청마다 파일 1개와 단일 metadata 배열(attachmentId, displayName, categoryId)을 보내며, 본문과 썸네일을 합쳐 최대 3개 요청을 동시에 처리한다. 전체 첨부 수에 5개 제한을 두지 않는다. 관리용 영구 업로드 `/assets/upload`로 fallback하지 않는다.

상태는 전송 준비·전송 중·서버 처리 확인 대기·완료·실패·취소다. 파일별 진행률, 실패 파일만 재시도, 파일 재선택, 취소·제거를 제공한다. 성공 시 attachmentId/id/url/retentionStatus/expiresAt을 검증하고, 동일 첨부 재시도는 같은 ID를 사용한다. IN_PROGRESS는 제한된 대기 후 다시 확인하며 KEY_CONFLICT/EXPIRED는 새 UUID의 명시적 재첨부를 요구한다.

#### 최신 문서의 목적지 갱신

CodeMirror StateField는 편집 트랜잭션마다 첨부 위치를 갱신한다. 업로드 성공 시 현재 세션이 소유한 유효한 위치에만 정상 이미지 Markdown을 반영한다. 기존 이미지 복구 시에는 원래 대상이 여전히 유효한지 확인하고 설명, 제목과 공유 정의를 사용하는 일반 링크를 보존한다. 정보 탭에서도 편집 상태와 실행 취소 기록을 유지한다.

삭제한 첨부의 늦은 응답은 무시한다. 원본이 없는 미완료 첨부를 복원하면 파일 재선택을 안내한다. 코드 펜스 안의 첨부는 문법 복구까지 기다리거나 유효한 위치에 반영할 수 있다. 완료 반영을 실행 취소하면 자동 반영을 멈추며 다시 실행하거나 명시적으로 반영할 때 성공 URL을 재사용한다.

#### 미리보기·자원 수명

전송 중에는 별도 UI에 파일명·진행률이 표시된다. 정상 이미지 Markdown은 성공 이후에만 생성한다. 성공하면 canonical URL을 사용하고 전송용 파일을 해제한다. 실패·사용자 취소 시 재시도할 원본은 유지하고, 참조 제거·문서 전환·언마운트 시 요청을 중단하고 자원을 정리한다. 글 ID별 큐가 늦은 응답을 격리한다. 정상 임시 Asset은 클라이언트가 임의 삭제하지 않는다.

미리보기 Worker에는 현재 Markdown을 전달하고, 최종 이미지는 실제 저장되는 canonical URL과 동일하게 렌더링한다. 임시 첨부는 공통 관리 목록에 추가하지 않으며 현재 편집 세션의 응답을 썸네일 후보로 따로 제공한다. 성공 POST 이후 이미지 GET 실패는 별도의 미리보기 실패다.

#### 글 저장과 실패 복구

저장·보관·발행·기존 수정은 미완료/실패/취소/유실 첨부 및 미완료 썸네일이 남으면 중단한다. 첨부 위치가 열린 펜스 등 미완성 문법에 있는 경우도 해소를 안내하되 일반 코드 예제와 literal에는 적용하지 않는다. 저장은 추가 파일 전송 없이 최신 본문과 썸네일을 `POST /admin/posts` 또는 `PATCH /admin/posts/:id`로 보낸다. 서버 #132가 글 저장 트랜잭션에서 영구 보존으로 전환한다.

실제 게시글 요청 동안만 폼·CodeMirror 편집과 중복 제출을 잠그고, 실패 시 입력과 성공 URL을 유지한다. 400 ASSET_REFERENCE_INVALID / 409 ASSET_REFERENCE_UNAVAILABLE의 invalidReferences 항목(field/url/reason/placeholderId)을 그대로 표시하며 해당 참조만 파일 재선택·주소 제거로 복구한다. 캐시된 이미지가 보여도 72시간 만료 여부는 서버 오류를 따른다.

첨부 전송과 글 저장은 별개다. 미저장 내용/로컬 파일은 새로고침·탭 닫기·화면 이동 후 복구되지 않음을 상시 안내하며, 미저장 상태에서 beforeunload 경고를 제공한다. 자동 저장 완료로 표시하지 않는다.

### 5.4 프리뷰 모드

#### 3가지 모드

| 모드 | 레이아웃 | 활성화 |
|---|---|---|
| 에디터 + 프리뷰 | 2컬럼 (좌: 에디터, 우: 프리뷰) | 토글 ON (기본값) |
| 에디터만 | 에디터 전체 너비 | 토글 OFF |
| 프리뷰 모달 | 에디터만 모드에서 모달 오버레이 | 버튼 클릭 |

#### UI

```
┌─ 모드 전환 ─────────────────────────────────────┐
│ [에디터 + 프리뷰 🔘]  [에디터만 ⚪]   [👁 미리보기] │
└─────────────────────────────────────────────────┘
```

- "에디터 + 프리뷰" / "에디터만": 라디오 토글
- "👁 미리보기": 에디터만 모드에서만 활성화, 클릭 시 프리뷰 모달 오픈
- 에디터 + 프리뷰 모드에서도 "👁 미리보기" 클릭 시 모달 오픈 가능

#### 프리뷰 모달

```
┌─ 프리뷰 ───────────────────────────── [X 닫기] ─┐
│                                                   │
│  마크다운 렌더링된 본문                             │
│  (F-02 PostContent 컴포넌트 재활용)                │
│  (typography.css 스타일 적용)                      │
│                                                   │
└───────────────────────────────────────────────────┘
```

- 전체 화면 오버레이 모달
- Esc 키 또는 X 버튼으로 닫기
- 모달 열림 시 body 스크롤 잠금

#### 반응형 동작

| 뷰포트 | 기본 모드 | 동작 |
|---|---|---|
| XL 이상 (1280px+) | 에디터 + 프리뷰 | 2컬럼, 토글 가능 |
| XL 미만 | 에디터만 | 프리뷰는 모달로만 제공 |

### 5.5 스크롤 동기화

에디터와 프리뷰가 나란히 있을 때 (에디터 + 프리뷰 모드), 에디터 스크롤에 프리뷰가 동기화된다.

#### 구현 방식

비율 기반 스크롤 동기화:

```typescript
function syncScroll(editorView: EditorView, previewEl: HTMLElement) {
  const editorScrollInfo = editorView.scrollDOM;
  const scrollRatio = editorScrollInfo.scrollTop /
    (editorScrollInfo.scrollHeight - editorScrollInfo.clientHeight);

  previewEl.scrollTop = scrollRatio *
    (previewEl.scrollHeight - previewEl.clientHeight);
}
```

- 에디터 스크롤 → 프리뷰 동기화 (단방향)
- `requestAnimationFrame`으로 스로틀링
- 프리뷰를 직접 스크롤해도 에디터에 영향 없음 (사용자 자유 탐색)

### 5.6 컴포넌트 구조 (FSD)

| 계층 | 파일 | 역할 |
|---|---|---|
| `features` | `post-editor/ui/markdown-editor.tsx` | CM6 에디터 (기존 textarea 교체) |
| `features` | `post-editor/ui/markdown-toolbar.tsx` | 서식 툴바 15개 버튼 (신규) |
| `features` | `post-editor/ui/markdown-preview.tsx` | 현재 Markdown 프리뷰 |
| `features` | `post-editor/ui/preview-modal.tsx` | 프리뷰 모달 (신규) |
| `features` | `post-editor/ui/markdown-preview.worker.ts` | 프리뷰 Web Worker (기존) |
| `features` | `post-editor/lib/markdown-commands.ts` | CM6 서식 명령 (신규) |
| `features` | `post-editor/lib/image-handler.ts` | 이미지 삽입/관리 (신규) |
| `features` | `post-editor/lib/scroll-sync.ts` | 스크롤 동기화 (신규) |
| `shared` | `lib/markdown.ts` | unified.js 렌더링 파이프라인 (기존) |

### 5.7 데이터 흐름

```
PostForm → PostEditSession
  ├─ MarkdownEditor → 서식 명령 및 본문 변경 → CodeMirror 상태 갱신
  ├─ 파일 선택·붙여넣기·드롭 → 검증 → 첨부 범위와 위젯 등록
  ├─ AttachmentQueue → 개별 전송 → 현재 범위 또는 썸네일에 성공 URL 반영
  ├─ 저장 → 첨부 검증 → 스냅샷 생성 및 잠금 → 요청 종료 시 해제
  │
  ├─ 프리뷰 모드
  │   ├─ 에디터+프리뷰: 2컬럼 + scrollSync
  │   ├─ 에디터만: 단일 컬럼
  │   └─ 프리뷰 모달: PreviewModal
  │
  └─ MarkdownPreview
      └─ contentMd → Worker → HTML
```

## 6. API 연동

| 메서드 | 경로 | 용도 | 비고 |
|---|---|---|---|
| POST | `/assets/upload/temporary` | 편집기 임시 첨부 단건 즉시 업로드 | metadata 배열의 attachmentId, 최대 3 동시 요청 |

- 에디터 자체는 API를 직접 호출하지 않음
- F-23과 문서별 AttachmentQueue를 공유하며 제출 시 미완료 상태만 검사

## 7. 수용 기준

- [ ] CodeMirror 6으로 에디터가 교체되어 있다
- [ ] 줄 번호가 표시된다
- [ ] 마크다운 구문 하이라이팅이 적용된다
- [ ] 15개 서식 버튼이 툴바에 표시된다
- [ ] 각 서식 버튼이 올바른 마크다운 문법을 삽입/토글한다
- [ ] Ctrl+B(볼드), Ctrl+I(이탤릭), Ctrl+K(링크) 단축키가 동작한다
- [ ] 이미지 파일을 에디터에 드래그 앤 드롭하면 즉시 업로드를 시작하고 완료 후 프리뷰에 표시된다
- [ ] 클립보드에서 이미지를 붙여넣으면 즉시 업로드를 시작하고 완료 후 프리뷰에 표시된다
- [ ] 툴바 이미지 버튼으로 파일을 선택하면 즉시 업로드를 시작하고 완료 후 프리뷰에 표시된다
- [ ] 전송 중 위젯은 Markdown에 포함되지 않는다
- [ ] 이미지 파일 검증 (형식: JPEG/PNG/GIF/WebP/SVG, 크기: 10MB) 이 동작한다
- [ ] 이미지 파일 검증 실패 시 토스트 에러 메시지가 표시되고 삽입이 중단된다
- [ ] 이미지 업로드 실패 시 에러 메시지가 표시되고 저장이 중단된다
- [ ] 대기 중 이미지 개수가 표시된다
- [ ] "에디터 + 프리뷰" 모드에서 2컬럼 레이아웃으로 동작한다
- [ ] "에디터만" 모드에서 에디터가 전체 너비를 사용한다
- [ ] "프리뷰 모달"이 전체 화면 오버레이로 열린다
- [ ] XL 미만에서는 에디터만 모드가 기본이다
- [ ] 에디터+프리뷰 모드에서 스크롤이 동기화된다
- [ ] 실시간 프리뷰가 300ms 디바운스로 동작한다 (Web Worker 유지)
- [ ] 다크모드에서 CM6 에디터 테마가 디자인 토큰에 맞게 적용된다
- [ ] 접근성: 툴바 버튼 aria-label, 키보드 네비게이션 (A-01 참조)
- [ ] Storybook story 작성 (F-38 참조)

## 8. 에지 케이스

| 케이스 | 처리 |
|---|---|
| 이미지 형식/크기 검증 실패 | 토스트 에러 메시지, 삽입 중단 |
| 매우 큰 마크다운 문서 (10,000줄+) | CM6의 가상 스크롤이 처리, Web Worker 프리뷰 유지 |
| 코드블록 안에 `pending-upload:` 텍스트 입력 | 실제 이미지 목적지와 코드·prose literal을 구분하며 소유 첨부의 미완성 펜스는 원본을 유지 |
| 이미지 삽입 후 Undo (Ctrl+Z) | 미완료 전송은 첨부 제거 시 취소하고 성공 URL은 undo/redo 복원에 재사용한다. 원본 유실은 재선택 안내 |
| 여러 이미지 동시 드래그 앤 드롭 | 각각 별도 uuid, 순차 삽입 |
| 프리뷰 모달 열린 상태에서 Esc | 모달 닫기 (에디터 포커스 복원) |
| CM6 로드 실패 (번들 에러) | textarea 폴백 또는 에러 메시지 |

## 9. 의존성

- F-19 관리자 로그인 (인증)
- F-02 글 상세 (`PostContent` 마크다운 렌더링 - 프리뷰 재활용)

## 10. 미해결 사항

없음. 모든 사항 확정됨.
