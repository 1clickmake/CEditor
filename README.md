# CEditor — Ultra-Lightweight Vanilla JS WYSIWYG Editor

[English](#english) · [한국어](#한국어)

---

<a id="english"></a>
## English

**CEditor** (formerly *Asamiya Editor*) is a zero-dependency, ultra-lightweight (~20KB) pure Vanilla JavaScript WYSIWYG rich text editor with a modern Glassmorphism UI. It powers **[CRust](https://crust.cmake.work)** and **[CBoard](https://cboard.cmake.work)**.

### Key Features

- **Zero Dependencies**: Pure Vanilla JS + CSS (~20KB). No jQuery, no bundler required.
- **Glassmorphism Toolbar**: Font size (`12px`–`36px`), text/highlight color pickers, headings (`H1`/`H2`/`P`), blockquote, divider, alignment, lists, tables, YouTube embed, and HTML source toggle.
- **Drag & Drop Upload + Smart File Card**: Upload images directly or attach files rendered as clean `.ceditor-file-card` download widgets (with optional Base64 fallback when no server endpoint is configured).
- **Multi-Instance Safe**: Uses scoped `data-role` selectors instead of duplicate DOM IDs so multiple editors can live on the same page.
- **Security Hardened**: Blocks unsafe `javascript:` links (`http://`, `https://`, `/` only) and strictly validates YouTube video IDs.

### Quick Start

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<link rel="stylesheet" href="/static/editor/ceditor.css">

<div id="editor"></div>

<script src="/static/editor/ceditor.js"></script>
<script>
  const editor = new CEditor('#editor', {
    placeholder: 'Write your content here...',
    height: '340px',
    imageUploadUrl: '/api/editor/upload',
    fileUploadUrl: '/api/editor/file-upload',
    csrfToken: '...'
  });

  // Read / write HTML
  const html = editor.getHTML();
  editor.setHTML('<p>Updated content</p>');
</script>
```

---

<a id="한국어"></a>
## 한국어

**CEditor**(구 *Asamiya Editor*)는 외부 라이브러리 의존성 없이 순수 바닐라 JS + CSS(~20KB)만으로 동작하는 초경량 글래스모피즘 위지윅(WYSIWYG) 웹 에디터입니다. **[CRust](https://crust.cmake.work)**와 **[CBoard](https://cboard.cmake.work)**의 공식 에디터로 사용됩니다.

### 주요 특징

- **의존성 0%**: jQuery나 별도 빌드 도구 없이 `ceditor.css` · `ceditor.js` 두 파일만으로 즉시 동작합니다.
- **글래스모피즘 툴바**: 글자 크기(`12px`~`36px`), 글자/배경 색상, 제목(`H1`/`H2`/`P`), 인용구, 구분선, 정렬, 목록, 표 삽입, 유튜브 임베드, HTML 소스 편집 모드를 기본 제공합니다.
- **드래그 & 드롭 업로드 · 스마트 파일 카드**: 이미지 드롭 즉시 업로드 및 첨부파일 인라인 카드(`.ceditor-file-card`) 삽입을 지원하며, 업로드 URL이 없는 정적 환경에서는 Base64 폴백을 지원합니다.
- **다중 에디터 안전 설계**: 중복 ID 없이 `data-role` 스코프 셀렉터를 사용해 한 페이지에 여러 에디터를 띄워도 충돌하지 않습니다.
- **보안 강화**: 링크 삽입 시 `javascript:` 스킴을 차단하고 유튜브 영상 ID를 엄격히 검증합니다.

### 빠른 시작

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<link rel="stylesheet" href="/static/editor/ceditor.css">

<div id="editor"></div>

<script src="/static/editor/ceditor.js"></script>
<script>
  const editor = new CEditor('#editor', {
    placeholder: '여기에 내용을 입력하세요...',
    height: '340px',
    imageUploadUrl: '/api/editor/upload',
    fileUploadUrl: '/api/editor/file-upload',
    csrfToken: '...'
  });

  const html = editor.getHTML();
  editor.setHTML('<p>새 본문</p>');
</script>
```

---

## Links & Ecosystem

- **Demo**: https://ceditor.cmake.work
- **Community & Docs**: https://forum.cmake.work/page/ceditor
- **License**: MIT License
