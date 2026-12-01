# REFLOW — 디자인 시스템 & 작업 규칙
이 문서는 화면을 만들기 전에 따르는 시스템 기준입니다.
색·글자·간격, 화면 구조와 컴포넌트, 화면 문구, 코드 작성 규칙을 정해 두었습니다.
**a2ui(그라데이션 배경 + 유리 면)**를 네 화면(랜딩 · 프로토타입 두 개 · 실험)의 공통 디자인 시스템으로 씁니다. (2-4)
작업은 Cursor에서 하고, 완성된 싱글 HTML은 Vercel에 올려 배포합니다.

## 1. 프로젝트 맥락

**REFLOW**는 ChatGPT, Claude, Gemini, Perplexity 등 여러 AI에 흩어진 대화를 **작업 단위**로 모아,
어디까지 정했는지 확인하고 하던 대화로 바로 이어갈 수 있게 해주는 **'대화 작업대'** 서비스다.
(대학원 '시스템과 사용자 경험' 7조 조별과제)

### 해결하려는 문제
- 과제·업무·여행 계획을 각각 다른 AI 창에서 묻다 보면 **어느 창에서 무슨 이야기를 했는지 잊는다.**
- 다른 일을 하다 돌아오면, 중간에 바뀐 조건(예: 예산)을 놓친 채 예전 결정대로 이어 간다.

### 핵심 키워드 → 디자인 원칙으로 번역

| 키워드 | 의미 | 화면에서 지키는 원칙 |
|---|---|---|
| 작업기억 | 한 번에 다룰 수 있는 정보량이 제한됨 | 작업 상태는 섹션당 짧은 줄 몇 개로 보여준다. 길면 '더 보기'로 접는다. |
| 맥락 유지 | 여러 대화를 오가도 흐름과 결론을 잃지 않음 | 모든 작업 상태가 같은 구조(목표 · 정한 것 · 남은 일)를 쓴다. 순서를 바꾸지 않는다. |
| 외재적 인지부하 | 정보가 흩어진 방식 때문에 생기는 불필요한 부담 | 색·아이콘·장식으로 구분하지 않고 **위계(크기·굵기·여백)**로 구분한다. |
| 인지적 오프로딩 | 기억할 내용을 외부 도구에 맡김 | 작업 상태만 보고 다음 행동을 알 수 있어야 한다. '다음 행동'은 따로 한 칸으로 모아 둔다. |

### 핵심 기능 (prototype_1129 기준)

| 기능 | 설명 |
|---|---|
| 상태 초안 정리 | 대화 끝에서 AI가 **목표 · 정한 것 · 남은 일**로 작업 상태 초안을 만든다 |
| 근거 보기 | 상태 각 줄의 근거가 된 원문 메시지를 강조해 보여준다 |
| 확인 · 상태 수정 | 사용자가 초안을 확인하면 '확인함', 고치면 '내가 고침'으로 표시한다 |
| 이어가기 | 다음 행동에서 그 작업의 대화로 돌아가 이어서 작업한다 |

### 보조 기능

| 기능 | 설명 |
|---|---|
| 찾기 | 작업 · AI · 목표 · 정한 것에서 검색, AI 칩으로 걸러 보기 |
| 진행 상태 | 검토 중 / 응답 대기 / 보류 / 완료 (사용자가 고른다) |
| 두 가지 보기 | ① 채팅 화면 위에 여는 **패널** ② 작업 목록 · 작업 상태 · 다음 행동을 한 화면에 보는 **전체 작업대** |
| 대화 추가 | 다른 AI에서 나눈 대화를 작업에 연결한다 (대화 주소를 넣으면 '대화로 가기'가 그 주소를 연다) |

### 서비스 흐름
```
AI 채팅 중 상태 초안 정리 → 작업 상태(목표 · 정한 것 · 남은 일) 확인
→ 근거 보기로 원문과 비교 → (맞음) 확인했어요  /  (틀림) 상태 수정
→ 전체 작업대에서 다른 작업 살피기 → 다음 행동의 이어가기 → 원래 대화에서 이어서 작업
```

### 산출물과 검증

| 파일 | 역할 |
|---|---|
| `index.html` | 랜딩 · 참여자용 사용 가이드. 배포 주소의 첫 화면(`/`). 프로토타입은 `prototype_1129.html`로 연결한다 |
| `prototype_1129.html` | **현재 기준 프로토타입** (발표 덱 기준, 작업 상태 화면) |
| `prototype.html` | 1차 시안 (대화별 요약 카드 화면). 기록용으로 남겨 둔다 |
| `experiment.html` | A/B 비교 실험 (A 채팅만 / B 채팅 + 작업 상태 카드). 결과는 팀 시트로 자동 전송 |

- 모두 **싱글 HTML 1개**로, 교수님·원우가 직접 눌러 써 볼 수 있어야 한다.
- 실험 설계(과제 · 후보 · 배정 순서 · 기록 기준)는 `사용자경험 1차 수정안 내용.md` 3·4장을 따른다.
- 실험용 측정 기능(타이머, 클릭 기록 등)은 **요청이 있을 때만** 추가한다.

---

## 2. 디자인 토큰 (Figma 변수와 1:1 대응)

### 2-1. 규칙
1. 컴포넌트 CSS에서는 **시맨틱 토큰(`--color-*`)과 a2ui 토큰(`--bg-page`, `--glass*`, `--shadow-*`)만** 쓴다. 프리미티브(`--indigo-*`, `--gray-*`)를 직접 쓰지 않는다. `color-mix()` 안에서도 같다.
2. `:root`(와 다크 모드 토큰 블록) 밖에서 **HEX·RGB 값을 직접 쓰지 않는다.**
3. 토큰에 없는 값이 필요하면 임의로 만들지 말고, 먼저 사용자에게 제안한다. 확정되면 **Figma 변수와 이 문서를 함께** 갱신한다.
4. CSS 변수 이름은 Figma 변수의 Code syntax와 같다. (Figma `primary/main` → `var(--color-primary-main)`)

### 2-2. 컬러 — 시맨틱 (Figma 컬렉션: `Color` / 모드: `Light`)

| Figma 변수 | CSS 변수 | 참조 | HEX | 용도 | 주의 |
|---|---|---|---|---|---|
| primary/main | `--color-primary-main` | indigo-900 | #241C4B | 주요 버튼, 선택된 필터 칩 | 메인 컬러 |
| primary/sub | `--color-primary-sub` | indigo-600 | #554A99 | 링크, 포커스 링, 선택 표시, 랜딩 제목 강조 | 흰 배경 7.4:1. 장식용 강조는 **한 화면에 2곳까지** (7장) |
| primary/light | `--color-primary-light` | indigo-400 | #948DD9 | 보조 그래픽 요소, 포커스 후광 | **텍스트 금지** (대비 2.97:1) |
| primary/point | `--color-primary-point` | ochre-500 | #E4A339 | '정한 것'(1차 시안의 '미정') 표시점 | **텍스트 금지**, 다른 곳에 쓰지 않음 |
| text/primary | `--color-text-primary` | gray-900 | #1A1924 | 제목, 본문 | |
| text/secondary | `--color-text-secondary` | gray-600 | #5A5A64 | 보조 설명, 메타 정보, **유리 위의 흐린 글자** | 회색·유리 배경 위에서도 OK |
| text/tertiary | `--color-text-tertiary` | gray-500 | #72727B | placeholder, 불투명한 흰 면 위 캡션 | **흰 배경 위에서만.** 유리·회색 위에서는 4.5:1 미달 |
| text/disabled | `--color-text-disabled` | gray-400 | #A4A4AC | 비활성 상태 | 읽어야 하는 텍스트에 쓰지 않음 |
| text/status | `--color-text-status` | indigo-500 | #7166BC | 개수·상태값 강조 | 흰 배경 위에서만 |
| text/inverse | `--color-text-inverse` | gray-0 | #FFFFFF | 어두운 배경 위 텍스트 | |
| border/default | `--color-border-default` | gray-300 | #D2D2D8 | 입력창·버튼·칩 같은 조작 요소 테두리 | |
| border/light | `--color-border-light` | gray-200 | #E6E6EB | 구분선, 탭 선택 표시의 1px 선 | |
| border/primary | `--color-border-primary` | indigo-200 | #D8D7F8 | 근거 강조 테두리, 선택 후광 | |
| bg/white | `--color-bg-white` | gray-0 | #FFFFFF | 불투명한 면(모달, 입력창) | |
| bg/gray | `--color-bg-gray` | gray-100 | #F2F2F6 | 그라데이션이 뜨기 전 바탕, 토글 바탕 | |
| bg/raised | `--color-bg-raised` | gray-0 | #FFFFFF | 토글 · 탭의 선택 표시처럼 한 겹 올라온 면 | **Figma 미등록**. 다크에서 gray-800 |
| bg/primary-subtle | `--color-bg-primary-subtle` | indigo-100 | #EBEBFD | 근거 하이라이트, '검토 중' 배지, hover 틴트 | |
| bg/primary-faint | `--color-bg-primary-faint` | indigo-50 | #F6F6FF | 랜딩 섹션 띠 | **Figma 미등록**. text/tertiary 금지(4.43:1) |
| status/success | `--color-status-success` | green-700 | #1E7546 | '완료', 성공 메시지 | |
| status/success-bg | `--color-status-success-bg` | green-50 | #E3F8E9 | 성공 배경 | |
| status/warning | `--color-status-warning` | amber-700 | #9D580C | '응답 대기', '확인 전', '초안 없음' | |
| status/warning-bg | `--color-status-warning-bg` | amber-50 | #FFEFDE | 경고 배경 | |
| status/error | `--color-status-error` | red-700 | #B33736 | 오류, 삭제 | |
| status/error-bg | `--color-status-error-bg` | red-50 | #FFEDEB | 오류 배경 | |

### 2-3. 그 밖의 토큰

| 구분 | 토큰 | 값 | 용도 | Figma 상태 |
|---|---|---|---|---|
| Radius | `--radius-1depth` | 8px | 가장 큰 박스: 카드, 패널, 작업대 칸, 섹션 박스 | 등록됨 (Radius 섹션) |
| Radius | `--radius-2depth` | 6px | 박스 안 요소: 버튼, 입력창, 필터 칩, 토글 | 등록됨 |
| Radius | `--radius-flag` | 4px | 작은 배지·태그 | 등록됨 |
| Spacing | `--space-1` ~ `--space-8` | 4 / 8 / 12 / 16 / 20 / 24 / 32 / 48px | 여백·간격 | **미등록 (제안값)** |
| Shadow | `--shadow-overlay` | 0 8px 24px rgba(36, 28, 75, 0.12) | 채팅 위 패널, 모달 | **미등록 (제안값)** |
| Shadow | `--shadow-card` | 0 4px 16px rgba(36, 28, 75, 0.08) | 그라데이션 위에 놓인 카드 · 박스 (2-4) | **미등록** |
| Shadow | `--shadow-card-hover` | 0 6px 20px rgba(36, 28, 75, 0.12) | 누를 수 있는 카드의 hover | **미등록** |
| Focus | `--focus-ring` / `--focus-ring-offset` | 2px solid var(--color-primary-sub) / 2px | 키보드 포커스 | 미등록 (코드는 2-6에 포함) |

- 원형(`border-radius: 50%`)은 상태 표시점(dot)에만 쓴다.
- 8px보다 큰 radius, pill 형태 버튼은 쓰지 않는다.
- `box-shadow`는 위 그림자 토큰 3개, 또는 선 대신 쓰는 **시맨틱 색의 링**(`0 0 0 1px var(--color-border-light)`, `inset 0 0 0 1px var(--color-border-primary)`, 포커스 후광)만 쓴다.

### 2-4. a2ui — 공통 스타일 (그라데이션 배경 + 유리 면)

네 화면 모두 같은 토큰과 규칙을 쓴다. 회색 바탕 위에 흰 카드를 놓는 대신, **옅은 인디고 그라데이션 바탕 위에 반투명한 유리 면**을 올려 위계를 만든다.

| 토큰 | 라이트 | 다크 | 용도 |
|---|---|---|---|
| `--bg-page` | 인디고 200·300과 오커 50을 섞은 radial 3겹 + 세로 linear 1겹 | 인디고 800·700, 오커 700 기반 | **페이지 바탕 한 겹에만** |
| `--glass` | gray-0 64% | gray-900 62% | 상단바, 채팅 왼쪽 목록, 말풍선 |
| `--glass-strong` | gray-0 80% | gray-900 80% | 작업대 칸, 찾기 바, 카드, 패널 |
| `--glass-light` | gray-0 35% | — | 실험 화면의 대화 상자처럼 안에 흰 말풍선이 놓이는 넓은 면 (`experiment.html`만) |
| `--glass-border` | gray-0 85% | gray-0 10% | 유리 면의 1px 테두리 |
| `--glass-blur` | blur(18px) saturate(140%) | 같음 | 유리 면의 `backdrop-filter` |

**규칙**
- **그라데이션은 `--bg-page` 하나뿐이고, 페이지 바탕에만 깐다.** 버튼 · 카드 · 배지 · 글자에 그라데이션을 쓰지 않는다.
- 바탕은 `body::before`에 `position: fixed`로 깐다. (iOS·iPadOS 사파리는 `background-attachment: fixed`를 무시한다)
- 유리 면은 **상단바, 패널, 작업대 칸, 찾기 바, 카드, 말풍선**에만 쓴다. 모달과 입력창은 불투명한 `--color-bg-white`.
- 카드 · 작업대 칸처럼 그라데이션 위에 놓인 큰 박스는 테두리 대신 `--shadow-card`로 구분한다. 말풍선 · 안내 상자 같은 작은 면은 `--glass-border` 선만 쓰고 그림자를 넣지 않는다.
- **유리 위 글자는 `--color-text-secondary` 이상**으로 쓴다. `--color-text-tertiary`는 불투명한 흰 면(입력창 placeholder 등)에서만 쓴다.
- 휴대폰에서 패널이 화면 전체를 덮을 때, 그리고 `prefers-reduced-transparency: reduce`일 때는 유리를 불투명한 `--color-bg-white`로 바꾼다.

### 2-5. 타이포그래피 (Figma `Typography` 섹션 기준)

폰트: **Pretendard** (CDN: `https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css`)
fallback: `-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif`

| 스타일 | 굵기 | 크기 | 행간 | 용도 |
|---|---|---|---|---|
| Heading 1 | Bold 700 | 20px | 1.4 | 화면 제목 (작업 현황, 작업대 칸 제목, 로고) |
| Heading 2 | Bold 700 | 18px | 1.4 | 작업 상태 제목, 섹션 제목 |
| Heading 3 | Bold 700 | 16px | 1.4 | 카드 제목 |
| Body | Regular 400 | 14px | 1.4 | 본문, 상태 항목 |
| Body Link | Regular 400 + underline | 14px | 1.4 | 링크 (`--color-primary-sub`) |
| Body Bold | Bold 700 | 14px | 1.4 | 섹션 라벨 (목표 · 정한 것 · 남은 일), 다음 행동 |
| Body Reading | Regular 400 | 14px | **1.6** | 여러 줄로 읽는 문단 (원문 대화, 설명). **Figma 미등록** |
| Body Small | Regular 400 | 12px | 1.4 | 메타 정보 (AI 이름, 수정 시각) |
| Body Small Bold | Bold 700 | 12px | 1.4 | 배지, 태그, 확인 여부 |
| Button Name | Bold 700 | 14px | 1.0 | 버튼 |

- 굵기는 Regular 400, Bold 700 두 가지만 쓴다. 로고도 700이다.
- 12px은 메타 정보와 배지에만 쓴다. 읽어야 하는 문장에 쓰지 않는다.
- 행간 1.4는 한 줄짜리 UI(버튼, 라벨, 카드 항목)용이다. 세 줄 넘게 이어지는 한글 문단은 `--lh-reading`(1.6)을 쓴다.
- 글자 크기를 바꾸려면 **Figma Typography를 먼저 바꾸고** 이 표를 갱신한다. 코드에서만 따로 키우지 않는다.

### 2-6. `:root` 기준 코드 (프로토타입 `<style>` 맨 위에 그대로 둔다)

```css
:root {
  /* Primitives — 컴포넌트에서 직접 쓰지 않는다 */
  --indigo-50: #f6f6ff; --indigo-100: #ebebfd; --indigo-200: #d8d7f8; --indigo-300: #bab7ec;
  --indigo-400: #948dd9; --indigo-500: #7166bc; --indigo-600: #554a99; --indigo-700: #403679;
  --indigo-800: #2f265d; --indigo-900: #241c4b; --indigo-950: #110b2a;
  --gray-0: #ffffff; --gray-50: #f9f9fb; --gray-100: #f2f2f6; --gray-200: #e6e6eb; --gray-300: #d2d2d8;
  --gray-400: #a4a4ac; --gray-500: #72727b; --gray-600: #5a5a64; --gray-700: #41414c;
  --gray-800: #2a2a35; --gray-900: #1a1924; --gray-950: #0d0c15;
  --ochre-50: #fff3e4; --ochre-100: #fee3bf; --ochre-300: #f8bf6c; --ochre-500: #e4a339; --ochre-700: #976712;
  --green-50: #e3f8e9; --green-700: #1e7546;
  --amber-50: #ffefde; --amber-700: #9d580c;
  --red-50: #ffedeb; --red-700: #b33736;

  /* Semantic — 컴포넌트는 이것만 쓴다 */
  --color-primary-main: var(--indigo-900);
  --color-primary-sub: var(--indigo-600);
  --color-primary-light: var(--indigo-400);
  --color-primary-point: var(--ochre-500);
  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-600);
  --color-text-tertiary: var(--gray-500);
  --color-text-disabled: var(--gray-400);
  --color-text-status: var(--indigo-500);
  --color-text-inverse: var(--gray-0);
  --color-border-default: var(--gray-300);
  --color-border-light: var(--gray-200);
  --color-border-primary: var(--indigo-200);
  --color-bg-white: var(--gray-0);
  --color-bg-gray: var(--gray-100);
  --color-bg-raised: var(--gray-0);
  --color-bg-primary-subtle: var(--indigo-100);
  --color-bg-primary-faint: var(--indigo-50);
  --color-status-success: var(--green-700);
  --color-status-success-bg: var(--green-50);
  --color-status-warning: var(--amber-700);
  --color-status-warning-bg: var(--amber-50);
  --color-status-error: var(--red-700);
  --color-status-error-bg: var(--red-50);

  /* Radius */
  --radius-1depth: 8px;
  --radius-2depth: 6px;
  --radius-flag: 4px;

  /* Spacing (제안값 — Figma 미등록) */
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px; --space-7: 32px; --space-8: 48px;

  /* Elevation */
  --shadow-overlay: 0 8px 24px rgba(36, 28, 75, 0.12);   /* 채팅 위 패널, 모달 */
  --shadow-card: 0 4px 16px rgba(36, 28, 75, 0.08);      /* 그라데이션 위 카드 · 박스 */
  --shadow-card-hover: 0 6px 20px rgba(36, 28, 75, 0.12);

  /* Focus */
  --focus-ring: 2px solid var(--color-primary-sub);
  --focus-ring-offset: 2px;

  /* Motion (2-7) */
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
  --duration-press: 140ms;
  --duration-ui: 200ms;
  --duration-modal: 250ms;
  --duration-drawer: 320ms;
  --duration-toast: 400ms;

  /* Typography */
  --font-family: "Pretendard", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
  --fs-h1: 20px; --fs-h2: 18px; --fs-h3: 16px; --fs-body: 14px; --fs-small: 12px;
  --fw-regular: 400; --fw-bold: 700;
  --lh-base: 1.4; --lh-button: 1; --lh-reading: 1.6;

  /* a2ui (2-4) */
  --bg-page:
    radial-gradient(900px 620px at 8% 0%, color-mix(in srgb, var(--indigo-200) 88%, transparent), transparent 70%),
    radial-gradient(760px 560px at 96% 18%, color-mix(in srgb, var(--ochre-50) 90%, transparent), transparent 70%),
    radial-gradient(1000px 700px at 70% 100%, color-mix(in srgb, var(--indigo-300) 62%, transparent), transparent 70%),
    linear-gradient(180deg, var(--indigo-50) 0%, var(--gray-100) 55%, var(--indigo-100) 100%);
  --glass: color-mix(in srgb, var(--gray-0) 64%, transparent);
  --glass-strong: color-mix(in srgb, var(--gray-0) 80%, transparent);
  --glass-border: color-mix(in srgb, var(--gray-0) 85%, transparent);
  --glass-blur: blur(18px) saturate(140%);
}

/* 투명도 줄이기: 유리 대신 불투명한 면 */
@media (prefers-reduced-transparency: reduce) {
  :root { --glass: var(--color-bg-white); --glass-strong: var(--color-bg-white); }
}
```

### 2-7. 모션 (`prototype.html` 구현 기준)

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `--duration-press` | 140ms | 버튼·칩 누름, hover |
| `--duration-ui` | 200ms | 테두리·배경 등 작은 상태 변화 |
| `--duration-modal` | 250ms | 모달 열고 닫기, 휴대폰 작업대의 목록 ↔ 상태 넘김 |
| `--duration-drawer` | 320ms | 채팅 위 패널 열고 닫기 |
| `--duration-toast` | 400ms | 토스트 |
| `--ease-out` | cubic-bezier(0.23, 1, 0.32, 1) | 기본. 나타나는 움직임 |
| `--ease-in-out` | cubic-bezier(0.77, 0, 0.175, 1) | 자리를 옮기는 움직임 |
| `--ease-drawer` | cubic-bezier(0.32, 0.72, 0, 1) | 패널 |

- 움직임은 **상태가 바뀌었다는 것을 알릴 때만** 쓴다. 장식용 반복 애니메이션은 쓰지 않는다.
- 카드 hover는 그림자가 `--shadow-card-hover`로 조금 짙어지는 것까지만 쓴다. 떠오르기(translate, scale)는 쓰지 않는다. (4-1)
- 스크롤 등장 효과는 opacity와 16px 이내 이동만 쓴다.
- `prefers-reduced-motion: reduce`에서는 전환을 끄거나 opacity만 남긴다. 스크롤 연동 장면은 최종 상태를 정적으로 보여준다.

### 2-8. 다크 모드 (프로토타입 두 개)

`html[data-theme="dark"]`에서 **시맨틱 토큰과 a2ui 토큰만 다시 매핑**하고 프리미티브는 그대로 둔다. 컴포넌트 CSS는 바꾸지 않는다.

| 시맨틱 | 라이트 | 다크 | 주의 |
|---|---|---|---|
| primary/main | indigo-900 | indigo-300 | 위의 글자는 text/inverse(indigo-950), 10.0:1 |
| primary/sub | indigo-600 | indigo-400 | |
| primary/point | ochre-500 | ochre-300 | 여전히 '정한 것' 표시점에만 |
| text/primary · secondary | gray-900 · gray-600 | gray-50 · gray-400 | secondary 7.0:1 |
| text/tertiary | gray-500 | gray-500 | **다크 배경 대비 3.65:1로 AA 미달 → 다크에서는 읽어야 하는 텍스트에 쓰지 않는다** |
| text/status | indigo-500 | indigo-400 | 5.85:1 |
| bg/white · gray · raised | gray-0 · gray-100 · gray-0 | gray-900 · gray-950 · gray-800 | |
| bg/primary-subtle | indigo-100 | indigo-950 | |
| border/default · light · primary | gray-300 · 200 · indigo-200 | gray-700 · 800 · indigo-700 | |
| shadow/overlay · card | rgba(36,28,75,.12) · .08 | rgba(0,0,0,.45) · .28 | |
| a2ui | 2-4 표 라이트 칸 | 2-4 표 다크 칸 | |

- **정리할 것:** 다크의 상태색 6개(success · warning · error와 각 배경)는 지금 HEX를 직접 쓴다. 2-1 규칙에 맞추려면 프리미티브(예: `--green-300`, `--green-900`)로 옮긴 뒤 참조해야 한다.
- 랜딩(`index.html`)과 실험(`experiment.html`)은 다크 모드를 지원하지 않는다.

### 2-9. 랜딩 전용 토큰 (`index.html`, Figma 미등록)

제품 화면 타이포(최대 20px)로는 랜딩 제목을 만들 수 없어 따로 둔다. **프로토타입 화면에는 쓰지 않는다.**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--fs-display-1` | clamp(2.5rem, 1.2rem + 6.2vw, 7.25rem) | 히어로·마무리 제목 (1440px에서 약 110px) |
| `--fs-display-2` | clamp(1.875rem, 1.1rem + 3.2vw, 4rem) | 섹션 제목 |
| `--fs-display-3` | clamp(1.25rem, 1rem + 1.1vw, 1.875rem) | 항목 제목 |
| `--fs-lead` / `--fs-body-lg` | 17~21px / 16px | 리드 문단 / 랜딩 본문 |
| `--lh-display` | 1.08 | 큰 제목 행간 (자간 -0.03 ~ -0.04em) |
| `--color-bg-inverse` | indigo-900 | 강조 섹션 띠 배경 |
| `--color-text-inverse-secondary` | indigo-200 | 강조 띠 위 보조 글자 (11.2:1) |
| `--color-border-inverse` | indigo-700 | 강조 띠 위 구분선 |
| 큰 버튼 `.btn--lg` | 높이 48px, 글자 16px | 히어로·마무리의 주요 행동에만 |

---

## 3. 레이아웃

### 3-1. 두 가지 보기 (prototype_1129)

| 보기 | 구조 | 규칙 |
|---|---|---|
| 채팅 위 패널 | 가짜 AI 채팅 화면 위 오른쪽에 열리는 패널 (폭 420px) | `--glass-strong` + `--glass-blur`, 왼쪽 1px `--glass-border`, `--shadow-overlay`. 작업 목록 → 작업 상태로 한 칸씩 들어가며 본다 |
| 전체 작업대 | 유리 상단바 + '작업 현황' 제목 + 찾기 바 + **3칸 작업대** | 최대 폭 1200px 가운데 정렬. 작업대는 `272px / 1fr / 288px`로 **작업 목록 · 작업 상태 · 다음 행동** |

- 기준 해상도는 1440 × 900이다.
- 1차 시안(`prototype.html`)의 전체 작업대는 카드 그리드(`repeat(auto-fill, minmax(320px, 1fr))`, 간격 `--space-4`)다.

| 구간 | 규칙 |
|---|---|
| 1200px 이상 | 패널이 열리면 채팅 본문을 밀어 'REFLOW 열기' 버튼이 가려지지 않게 한다 |
| 761 ~ 1100px (태블릿 · 폴더블 펼침 · 화면 분할) | 작업대를 2칸으로: 왼쪽에 작업 목록을 길게 두고, 오른쪽에 작업 상태 → 다음 행동을 쌓는다. 다음 행동이 목록 밑으로 밀려 '이어가기'가 안 보이지 않게 한다 |
| 760px 이하 (모바일) | 1칸. 작업 목록 → 작업을 누르면 작업 상태로 넘어가고 '← 작업 목록'으로 돌아온다. 채팅 왼쪽 목록을 숨기고, 화면 바깥 여백은 `--space-4`(16px). 패널은 화면 전체를 덮고 불투명하게 |

- 대시보드형 차트, 통계 위젯, KPI 카드는 만들지 않는다. 이 서비스는 대시보드가 아니라 **작업대**다.

### 3-2. 여백 원칙
- 작업대 칸 · 카드 안쪽 여백: `--space-5` (20px)
- 칸 안 섹션 사이: `--space-4` (16px), 섹션 라벨과 항목 사이: `--space-2` (8px)
- 화면 바깥 여백: `--space-7` (32px)
- 구분은 선보다 **여백**을 먼저 쓴다. 선이 필요하면 `--color-border-light` 1px만 쓴다. (작업대 칸 사이 구분선, 다음 행동 사이 구분선)

---

## 4. 컴포넌트

### 4-1. 작업 상태 (`.state`, prototype_1129)
작업대 가운데 칸과 패널에서 같은 구조를 쓴다. 순서를 바꾸지 않는다.

```
[제목]   작업 이름 (Heading 2) · AI 이름들 (Body Small)
[진행]   진행 상태 선택 · 마지막 갱신 시각
[확인]   (확인 전) "AI가 정리한 초안이에요" + [확인했어요]   /   (그 뒤) "확인한 상태예요 · 시각"
[목표]   ● 섹션 라벨(Body Bold) + 항목
[정한 것] ● 섹션 라벨 + 항목
[남은 일] ● 섹션 라벨 + 항목
[액션]   상태 수정 · 근거 보기
[관련 대화] 접기/펼치기. 대화마다 AI · 제목 · [대화로 가기]
```

- 섹션 표시점(8px 원): 목표 → `--color-primary-main`, 정한 것 → `--color-primary-point`, 남은 일 → `--color-primary-sub`. 라벨 글자는 모두 `--color-text-primary`. 색은 표시점에만 쓴다.
- 항목을 누르면 근거 보기가 열리며 그 항목의 원문이 강조된다.
- 항목이 비어 있으면 섹션을 숨기지 말고 "아직 없음"을 `--color-text-secondary`로 보여준다.
- 아직 초안이 없으면 점선 상자 안에 설명 2줄 + [상태 초안 정리] 버튼 1개.
- '확인 전' 안내 상자는 `--color-status-warning-bg` 바탕에 `--color-status-warning` 글자.

### 4-2. 작업 목록 행 (`.task-row`)
- 작업 이름(Body Bold) / AI 이름들(Body Small, `--color-text-secondary`) / 진행 상태 배지 · 확인 여부 · 갱신 시각.
- 선택된 행: `--color-bg-white` 바탕 + `inset 0 0 0 1px var(--color-border-primary)` 링.
- 정렬: 진행 상태(검토 중 → 응답 대기 → 보류 → 완료) → 최근 갱신 순.
- 목록 머리에 [대화 추가] 버튼(Secondary).

### 4-3. 다음 행동 (`.next-item`)
완료가 아닌 작업마다 하나씩, 위에서 아래로 쌓는다.

```
[할 일]   남은 일 첫 줄, 또는 '상태 초안 정리하기' · '대기 중인 업무 확인' · '완료 상태 직접 변경' (Body Bold)
[설명]   필요하면 한 줄 (Body, --color-text-secondary)
[작업]   작업 이름 링크 · 진행 상태 배지
[버튼]   {AI}에서 이어가기 / 정리하기 / 완료로 바꾸기  (Secondary, 오른쪽)
```

- 칸 안의 버튼은 모두 Secondary다. Primary를 행마다 반복하지 않는다.
- 작업 이름 링크는 글줄 높이를 유지한 채 누르는 영역만 위아래로 넓혀 32px 이상으로 한다.

### 4-4. 진행 상태 배지 (`.status-badge[data-progress]`)와 확인 여부 (`.check-flag[data-check]`)
배지는 Body Small Bold, 높이 22px, 좌우 여백 8px, radius `--radius-flag`.

| 진행 상태 | data 값 | 배경 | 텍스트 |
|---|---|---|---|
| 검토 중 | `review` | `--color-bg-primary-subtle` | `--color-primary-sub` |
| 응답 대기 | `waiting` | `--color-status-warning-bg` | `--color-status-warning` |
| 보류 | `hold` | `--color-bg-gray` | `--color-text-secondary` |
| 완료 | `done` | `--color-status-success-bg` | `--color-status-success` |

| 확인 여부 | data 값 | 글자 |
|---|---|---|
| 초안 없음 | `none` | Body Small Bold, `--color-status-warning` |
| 확인 전 | `draft` | Body Small Bold, `--color-status-warning` |
| 확인함 | `checked` | Body Small, `--color-text-secondary` |
| 내가 고침 | `edited` | Body Small, `--color-text-secondary` |

- 진행 상태는 사용자가 고른다. AI 초안은 진행 상태를 바꾸지 않는다.
- 확인 여부는 AI 초안을 사용자가 검증했는지다: 확인 전 → 확인함 / 내가 고침.

### 4-5. 요약 카드 (`.summary-card`, 1차 시안 prototype.html)
```
[메타]  AI 이름 · 테마 태그 · 수정 시각          [요약 상태 배지]
[제목]  Heading 3, 최대 2줄 말줄임
[확정]  ● 섹션 라벨(Body Bold) + 항목 최대 3줄
[미정]  ● 섹션 라벨 + 항목 최대 3줄
[다음 행동] ● 섹션 라벨 + 항목 최대 3줄
[액션]  근거 보기 · 요약 수정                      [바로 가기 →]
```
- 바탕 `--glass`, 테두리 없이 `--shadow-card`. hover는 `--shadow-card-hover`와 `--color-bg-primary-subtle` 22% 틴트. 떠오르기는 쓰지 않는다.
- 선택됨: 바깥선 2px `--color-primary-sub` + 불투명 `--color-bg-white`.
- 요약 상태 배지: 요약 초안 `draft`(bg-gray · text-secondary) / 확인 필요 `check`(warning) / 사용자 수정 `edited`(primary-subtle · primary-sub).

### 4-6. 버튼 (`.btn`)
높이 40px(작은 버튼 32px), 좌우 여백 16px, radius `--radius-2depth`, Button Name 타이포.

| 종류 | 배경 | 텍스트 | 테두리 | 쓰는 곳 |
|---|---|---|---|---|
| Primary | `--color-primary-main` | `--color-text-inverse` | 없음 | 영역당 **1개만**: 상태 초안 정리, REFLOW 열기, 저장 |
| Secondary | `--color-bg-white` | `--color-text-primary` | 1px `--color-border-default` | 이어가기, 대화 추가, 확인했어요, 취소 |
| Text | 투명 | `--color-primary-sub` | 없음 | 근거 보기, 상태 수정, 시연 안내 |

- hover: Primary는 opacity 0.9, Secondary는 배경 `--color-bg-gray`, Text는 밑줄.
- 비활성: 배경 `--color-bg-gray`, 텍스트 `--color-text-disabled`.

### 4-7. 찾기 바 (`.filter-bar`)
- 유리 면(`--glass-strong`) 위에 검색 입력과 AI 칩, 결과 개수를 한 줄로 둔다.
- 검색 입력: 밑줄형, placeholder `--color-text-tertiary`, 돋보기 아이콘 `--color-text-secondary`, focus 시 밑줄 `--color-primary-sub`.
- AI 필터 칩: 높이 32px, radius `--radius-2depth`.
  - 꺼짐: 배경 `--color-bg-white`, 테두리 `--color-border-default`, 텍스트 `--color-text-secondary`
  - 켜짐: 배경 `--color-primary-main`, 텍스트 `--color-text-inverse`
- 결과 개수는 `--color-text-status`로 "작업 5개" 형태로 보여준다.

### 4-8. 토글 · 탭 (`.theme-toggle`, `.chat__switch`)
- 바탕 `--color-bg-gray` 85%, radius `--radius-2depth`, 안쪽 여백 2px. 버튼 높이 **32px**.
- 선택 표시는 미끄러지는 면(`.tabs-indicator--pill`): `--color-bg-raised` + `0 0 0 1px var(--color-border-light)` 링. 그림자를 쓰지 않는다.
- 선택된 글자 `--color-text-primary`, 나머지 `--color-text-secondary`.

### 4-9. 근거 보기 (`.evidence`)
- 상태 항목을 누르면 원문 대화에서 근거 메시지를 강조한다.
- 강조: 배경 `--color-bg-primary-subtle`, 테두리 1px `--color-border-primary`, radius `--radius-2depth`.
- 강조된 메시지로 자동 스크롤하고, 다른 항목을 누르면 이전 강조를 지운다.

### 4-10. 상태 수정 (`.edit-form`)
- 목표 · 정한 것 · 남은 일을 각각 여러 줄 입력으로 수정한다. 줄 추가 · 삭제, '옮기기'로 다른 칸에 옮기기가 가능하다.
- 저장하면 확인 여부가 `edited`(내가 고침)로 바뀌고, 알림에 [실행 취소]를 준다.

### 4-11. AI 이름 표기
- AI는 **텍스트 라벨로만** 표기한다: ChatGPT, Claude, Gemini, Perplexity.
- 각 회사 로고나 브랜드 컬러를 쓰지 않는다. 모든 AI 라벨은 같은 스타일(Body Small, `--color-text-secondary`)이다.

### 4-12. 빈 상태 · 검색 결과 없음
- 일러스트·이모지 없이 짧은 문장 + 버튼 1개로 구성한다.
- 예: "조건에 맞는 작업이 없어요" + [필터 초기화]

---

## 5. 용어와 문구

### 5-1. 용어 사전 (화면 전체에서 이 단어만 쓴다)

**prototype_1129 · 랜딩 (현재 기준)**

| 쓰는 말 | 쓰지 않는 말 |
|---|---|
| 작업 | 프로젝트, 할 일, 카드 |
| 목표 / 정한 것 / 남은 일 | 확정 / 미정 / 다음 행동 (1차 시안 용어) |
| 작업 상태 | 요약, 요약카드 |
| 상태 초안 정리 | 요약하기, AI 정리 |
| 확인했어요 · 확인 전 / 확인함 / 내가 고침 | 승인, 검토 완료, 수정됨 |
| 상태 수정 | 편집, 고치기, 요약 수정 |
| 근거 보기 | 원문 보기, 출처 보기 |
| 이어가기 (`{AI}에서 이어가기`) · 대화로 가기 | 바로 가기, 이동, 열기 |
| 진행 상태: 검토 중 / 응답 대기 / 보류 / 완료 | 진행 중, 대기, 중단 |
| 전체 작업대 · 패널 · 작업 현황 | 대시보드, 홈, 사이드바, 팝업 |
| 대화 추가 | 대화 연결, 가져오기 |

**prototype.html (1차 시안)**: 카드 · 테마 · 확정 / 미정 / 다음 행동 · 요약 수정 · 바로 가기 · 요약 초안 / 확인 필요 / 사용자 수정.

**experiment.html**: 화면 이름과 질문 선택지를 같게 쓴다 — 이전 대화, 작업 상태 카드, 새 후보. 2차 과제의 힌트가 되는 말('바뀐 예산' 등)은 질문에 넣지 않는다.

### 5-2. 문구 톤
- 버튼은 짧게: "이어가기", "저장", "필터 초기화", "확인했어요"
- 안내·오류 문장은 해요체: "저장했어요", "대화 주소를 확인해 주세요"
- UI 안에 이모지를 쓰지 않는다. (README의 이모지는 문서용이다.)

### 5-3. 더미 데이터 (prototype_1129)
- 작업 5개(발표 · 보고서 · 여행 · 영어 발표 · 이사)와 대화 8개. AI 4종이 고루 섞이고, 한 작업에 여러 AI 대화가 붙는다.
- 진행 상태 4종과 확인 여부(초안 없음 · 확인 전 · 확인함 · 내가 고침)가 모두 화면에 한 번 이상 보이게 한다.
- 데이터 형태:

```js
// 작업
{
  id: "t01",
  title: "팀 과제 발표 구성",
  status: "review",           // review | waiting | hold | done (사용자가 고름)
  check: "draft",             // draft | checked | edited (AI 초안 확인 여부)
  drafted: false,             // 상태 초안을 만들었는지
  updatedAt: "2026-11-27T09:12",
  goal:      [{ text: "15분 안에 실험 설계가 왜 필요한지 설득하기", evidence: ["v01:m1"] }],
  decided:   [{ text: "A안 제외 — 실험 결과가 없어 뒷부분이 비어요", evidence: ["v01:m3"] }],
  remaining: [{ text: "B안 검토하기 (장면별 시간 배분)", evidence: ["v01:m5"] }]
}
// 대화
{ id: "v01", taskId: "t01", ai: "ChatGPT", title: "발표 구성안 A·B 비교", at: "2026-11-27T09:12", url: "",
  summary: "…", messages: [{ id: "m1", role: "user" | "ai", text: "..." }] }
```

---

## 6. 접근성
- 텍스트 대비는 WCAG AA(4.5:1) 이상. 2-2 표의 '주의' 칸을 지킨다. **유리 위 글자는 text/secondary 이상.**
- 모든 버튼·칩·행은 키보드로 이동·선택할 수 있다. 포커스는 `--focus-ring`으로 보인다. `outline: none`만 쓰고 대체 표시를 빼지 않는다.
- 클릭 영역은 최소 32 × 32px. 글줄 속 링크처럼 높이를 키울 수 없는 곳은 `padding`과 같은 크기의 음수 `margin`으로 누르는 영역만 넓힌다.
- 색만으로 상태를 구분하지 않는다. 배지와 확인 여부에는 항상 글자가 있다.
- 아이콘만 있는 버튼에는 `aria-label`을 단다.
- `prefers-reduced-motion: reduce`를 존중한다. (2-7)
- `prefers-reduced-transparency: reduce`에서는 유리를 불투명하게 바꾼다. (2-4)
- 터치 기기에서는 hover가 누른 뒤에도 남는다. 체크박스 문구처럼 누르는 요소에 hover 배경을 깔지 않는다.

---

## 7. 슬롭 디자인 금지 체크리스트

UI 코드를 만들기 전에 아래를 모두 통과해야 한다.

- [ ] 그라데이션은 `--bg-page` 한 겹뿐이고 페이지 바탕에만 썼다. 버튼 · 카드 · 배지 · 글자에 그라데이션 없음
- [ ] 유리 면(`--glass*`)은 상단바 · 패널 · 작업대 칸 · 찾기 바 · 카드 · 말풍선에만 썼다. 모달 · 입력창은 불투명
- [ ] 그림자는 `--shadow-overlay`(패널 · 모달), `--shadow-card` / `--shadow-card-hover`(그라데이션 위 큰 박스)뿐이다. 작은 면(말풍선 · 배지 · 탭 표시)에는 그림자 없음
- [ ] 유리 위 글자는 text/secondary 이상. 투명도 줄이기 설정에서 불투명하게 바뀐다
- [ ] 기본 파랑 버튼(#007bff, #3b82f6 계열 + 흰 글씨) 없음
- [ ] radius는 8 / 6 / 4px 세 가지만 썼다. pill 버튼 없음
- [ ] 아이콘은 의미가 있는 곳(검색, 닫기, 접기/펼치기)에만. 장식용 아이콘 없음
- [ ] 차트·통계 위젯으로 채운 화면 없음
- [ ] 네온, 이모지 없음
- [ ] 포인트 컬러(#E4A339)는 '정한 것'(1차 시안 '미정') 표시점에만 썼다
- [ ] `:root`와 다크 토큰 블록 밖에 HEX · RGB 값과 프리미티브 없음
- [ ] 장식용 강조색(primary-sub)은 한 화면에 2곳까지. 링크·포커스처럼 기능으로 쓰는 색은 세지 않는다. 보라 강조를 여기저기 뿌리면 대표적인 AI 티가 난다
- [ ] "X가 아니라 Y" 같은 대비 문장은 페이지에 1번만 쓴다
- [ ] 섹션마다 같은 모양의 보조 라벨을 붙이지 않는다
- [ ] 상태 항목을 한 줄 말줄임으로 자르지 않는다 (2줄까지 보이기)

**검사 도구:** [Open Design Agent Kit](https://github.com/feimacode/open-design-agent-kit)를 `.cursor/mcp.json`으로 연결해 두었다. 키트의 반드시 고칠 규칙 7개(Tailwind 기본 보라, 히어로 그라데이션, 이모지 아이콘, 왼쪽 색 테두리 카드, 지어낸 수치, 채움 문구 등)와 AI 티 자동 검사 5종도 통과해야 한다. 키트의 '히어로 그라데이션' 규칙은 a2ui 바탕(2-4)을 예외로 두고, 그 밖의 그라데이션에만 적용한다.

**선언 규칙:** UI 코드를 생성하기 전에 반드시 한 줄로 선언한다.
> "이 UI에서 슬롭 디자인을 피하기 위해 X로 처리했습니다."

---

## 8. 코드 규칙

### 8-1. 파일 구조 (싱글 HTML)
```
<head>  Pretendard CDN → <style>
          1) :root 토큰(+ 다크 · a2ui)  2) reset·base  3) layout  4) components  5) states  6) a2ui 공통 스타일
<body>  마크업 (채팅 화면 + 패널 + 전체 작업대)
<script>
          1) 더미 데이터  2) 상태(state)  3) 렌더 함수  4) 이벤트 연결
```
- 프레임워크·빌드 도구 없이 vanilla HTML/CSS/JS로 만든다. 외부 리소스는 Pretendard CDN만 쓴다. (실험의 결과 전송은 팀 시트의 Apps Script 주소 하나만 쓴다)
- 파일 하나만 열어도 동작해야 한다. (서버 없이 더블클릭으로 실행)
- 파일 이름은 영문 소문자로 쓴다: `index.html`, `prototype.html`, `prototype_1129.html`, `experiment.html`.

### 8-2. 이름 규칙
- 클래스는 BEM: `.task-row`, `.task-row__meta`, `.summary-card--selected`
- 상태는 data 속성: `data-progress="review|waiting|hold|done"`, `data-check="none|draft|checked|edited"`, `data-view="panel|workspace"`, `data-step="list|task"`
- JS 함수는 동사로 시작: `renderBoard()`, `openTaskEvidence(id)`, `saveState(id)`

### 8-3. 작성 원칙
- 수정은 **필요한 범위만** 바꾼다. 요청하지 않은 리팩터링·파일 분리를 하지 않는다.
- 과한 추상화(범용 유틸, 클래스 계층)를 만들지 않는다. 주변 코드 관례를 따른다.
- 주석은 코드만 봐서 알기 어려운 규칙에만 단다. (예: "진행 상태 → 최근 순으로 정렬")
- 테스트는 요청받았을 때만 작성한다.

### 8-4. Git
- 커밋·푸시는 **요청받았을 때만** 한다. 애매하면 먼저 확인한다.
- git config를 바꾸지 않는다. force push, hard reset 같은 되돌릴 수 없는 명령을 쓰지 않는다.
- `--no-verify` 같은 훅 건너뛰기 옵션을 쓰지 않는다.

---

## 9. 에이전트 응답 방식
작업 규칙이라 `.cursor/rules/agent-response.mdc`로 옮겼다.
