# 포트폴리오 디자인 시스템 — Figma 영감

타이포그래피 시스템(Pretendard Variable, 폰트 크기·행간·자간)은 별도 유지.
이 문서는 그 외 모든 시각 시스템을 정의한다.

---

## 핵심 원칙

**인터페이스는 순수한 흑백이다.** 색은 오직 콘텐츠(히어로 그래디언트, 제품 스크린샷)에서만 존재한다. 인터페이스 크롬(nav, 카드, 버튼, 레이블)에 색을 추가하지 않는다.

**pill과 원형 geometry만 허용한다.** 버튼은 50px 반지름(pill) 또는 50%(아이콘 버튼 원형). 직각 모서리는 금지다.

**dashed focus outline이 서명이다.** 모든 인터랙티브 요소의 focus 상태는 `dashed 2px`. solid outline 사용 금지.

**OpenType kern 전역 활성화.** `font-feature-settings: "kern"` — body와 주요 버튼에 명시.

---

## 색상

### 인터페이스 레이어 (유일한 색)
| 역할 | 값 |
|------|----|
| Pure Black | `#000000` — 모든 텍스트, 솔리드 버튼, 테두리 |
| Pure White | `#ffffff` — 모든 배경, 흰색 버튼, 다크 서피스 위 텍스트 |
| Glass Dark | `rgba(0,0,0,0.08)` — 연한 다크 오버레이, 보조 서피스 |
| Glass Light | `rgba(255,255,255,0.16)` — 다크/컬러 서피스 위 frosted glass |

### CSS 변수 (현재 적용값)
```css
--text-primary:   #000000
--text-secondary: rgba(0,0,0,0.55)
--text-tertiary:  rgba(0,0,0,0.38)
--accent:         #000000
--accent-hover:   rgba(0,0,0,0.75)
--accent-dim:     rgba(0,0,0,0.04)
--accent-border:  rgba(0,0,0,0.12)
--surface-2:      rgba(0,0,0,0.04)
--surface-3:      rgba(0,0,0,0.07)
--border:         rgba(0,0,0,0.08)
```

### 히어로 그래디언트 (유일한 컬러 사용처)
```css
background: linear-gradient(135deg, #00e87a 0%, #ffd000 28%, #7b2ff7 60%, #ff1f6e 100%);
```
- Electric green → Bright yellow → Deep purple → Hot pink
- 히어로 섹션 전용. 다른 영역에 사용 금지.

### 시맨틱 색 (AS-IS/TO-BE 전용, 인터페이스 크롬 사용 금지)
```css
--green:     #1aae39  / --green-dim: rgba(26,174,57,0.08)
--red:       #B91C1C  / --red-dim:   rgba(185,28,28,0.07)
```

---

## Border Radius

| 이름 | 값 | 사용처 |
|------|----|--------|
| Minimal | `2px` | 소형 링크 요소 |
| Subtle | `6px` (`--radius-sm`) | 소형 컨테이너, 이미지 |
| Comfortable | `8px` (`--radius`, `--radius-md`) | 카드, 다이얼로그 |
| Pill | `50px` | 탭 버튼, CTA 버튼 |
| Circle | `50%` | 아이콘 버튼, 원형 요소 |

---

## 버튼

### Black Pill (일반 페이지 CTA)
```css
background: #000000;
color: #ffffff;
border-radius: 50px;
padding: 12px 28px;
font-feature-settings: "kern";
```
```css
:hover  → background: rgba(0,0,0,0.78)
:focus  → outline: dashed 2px #000000; outline-offset: 3px
```

### White Pill (히어로 그래디언트 위 CTA)
```css
background: #ffffff;
color: #000000;
border-radius: 50px;
padding: 10px 22px;
font-feature-settings: "kern";
```
```css
:hover  → background: rgba(255,255,255,0.88)
:focus  → outline: dashed 2px rgba(255,255,255,0.8); outline-offset: 3px
```

### Glass Dark (라이트 서피스 위 보조 버튼)
```css
background: rgba(0,0,0,0.08);
color: #000000;
border-radius: 50%;  /* 아이콘 버튼 */
```

### Glass Light (다크/컬러 서피스 위 보조 버튼)
```css
background: rgba(255,255,255,0.16);
color: #ffffff;
border-radius: 50%;
```

---

## 컴포넌트

### 카드
```css
background: #ffffff;
border: 1px solid rgba(0,0,0,0.08);
border-radius: 8px;
```
hover: `translateY(-4px)` + shadow 강화

### Navigation
- 항상 흰 배경 (`background: #ffffff`)
- 하단 border: `1px solid rgba(0,0,0,0.08)`
- scroll 시: `background: rgba(255,255,255,0.97); backdrop-filter: blur(20px)`
- 로고·링크: 모두 Pure Black

### 태그 (`.tag`)
```css
color: #000000;
background: rgba(0,0,0,0.07);
border-radius: 9999px;
```

### 인사이트 박스 (`.insight`)
```css
background: rgba(0,0,0,0.04);
border: 1px solid rgba(0,0,0,0.08);
border-radius: 6px;
```

### 옵션 비교 — 선택됨 (`.opt-card.chosen`)
```css
border-color: rgba(0,0,0,0.3);
background: rgba(0,0,0,0.04);
```
badge/verdict: `background: rgba(0,0,0,0.08); color: #000000`

### Focus (전역)
```css
*:focus-visible {
  outline: dashed 2px #000000;
  outline-offset: 3px;
}
```
히어로 위: `outline: dashed 2px rgba(255,255,255,0.8)`

---

## 레이아웃

### 간격 단위
8px 기반. 주요 스케일: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 80px

### 컨테이너
- `--max-w: 1160px`
- 히어로: full-width 그래디언트, centered content
- 케이스 스터디: `max-width: 700px`

### 섹션 여백
`padding: clamp(80px,12vw,160px) clamp(24px,5vw,80px)`

---

## Depth & Elevation

| Level | 처리 | 사용처 |
|-------|------|--------|
| Flat (0) | 그림자 없음 | 배경, 본문 텍스트 |
| Surface (1) | 흰 카드 on 컬러/다크 섹션 | 카드, 제품 쇼케이스 |
| Elevated (2) | subtle shadow | 플로팅 카드, hover 상태 |

그림자는 절제해서 사용. 주된 depth 표현은 **배경 대비** (white content on gradient).

---

## Do / Don't

### Do
- 인터페이스에 흑백만 사용
- 버튼·탭에 pill(50px) 또는 circle(50%)
- focus outline은 항상 `dashed 2px`
- kern feature 전역 활성화
- 히어로에만 vivid gradient 허용

### Don't
- 인터페이스 크롬에 색 추가 금지 (파란 accent, 녹색 태그 등)
- 버튼에 직각 모서리 금지
- solid focus outline 금지
- 다크 테마 금지
