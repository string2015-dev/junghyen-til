# 261211 CSS 레이아웃 · position · Flexbox · 트랜지션 정리

## 🔑 오늘의 키워드

| 분류 | 키워드 |
|---|---|
| 기본 세팅 | `* { margin:0; padding:0 }` 초기화 · `a { text-decoration:none }` · `li { list-style:none }` · CSS 변수 `:root { --이름: 값 }` → `var(--이름)` |
| 박스 꾸미기 | `margin: 0 auto`(가운데) · `padding` · `border` · `border-radius` · `box-shadow` (`inset`) · `rgba()` 투명도 |
| float 레이아웃 | `float: left/right` · `.pull-left / .pull-right` · 부모 `overflow: hidden` (float 높이 잡기) |
| position | `static`(기본) · `relative` · `absolute` · `fixed` · `top/left` · `z-index` · 드롭다운 메뉴 (`display:none` → `:hover` 시 `block`) |
| Flexbox | `display:flex` · `flex-direction` · `justify-content` · `align-items` · `gap` · `flex: 1` · `html, body { height:100% }` |
| 인터랙션 | `:hover` `:focus` · `outline` · `transition` · `transform: scale()` · `tabindex="0"` |
| 이미지 | `border-radius: 50%`(원형) · `object-fit: cover` · 음수 margin(겹치기) · `background: 색 url() center / cover` |

---

## 1. 기본 세팅 — 초기화 & CSS 변수

```css
/* 브라우저 기본 여백/밑줄/점 제거 → 내가 원하는 대로 처음부터 */
* { margin: 0; padding: 0; }
a  { text-decoration: none; }   /* 링크 밑줄 제거 */
li { list-style: none; }        /* 목록 앞 점 제거 */

/* CSS 변수: 자주 쓰는 값을 한 곳에 → 바꿀 때 여기만 수정 */
:root {
    --line: #c8c8c8;
    --gap: 10px;
    --radius: 15px;
}
header { border-radius: var(--radius); }
```
- `:root` = `<html>` 요소 → 여기 선언한 변수는 **문서 전체**에서 사용 가능
- 변수 이름은 반드시 `--`로 시작, 사용할 땐 `var(--이름)`

---

## 2. 박스 꾸미기

| 속성 | 예시 | 의미 |
|---|---|---|
| `width` + `margin: 0 auto` | `body { width:960px; margin:0 auto; }` | 폭 고정 후 **좌우 자동 여백 → 가운데 정렬** |
| `padding` | `padding: 40px 50px;` | 안쪽 여백 (위아래 40, 좌우 50) |
| `border` | `border-top: 1px solid #c8c8c8;` | **두께 · 스타일 · 색** 3가지 |
| `border-radius` | `15px` / `50%` / `15px 0 0 15px` | 모서리 둥글게 (값 4개 = 좌상·우상·우하·좌하) |
| `box-shadow` | `0 10px 20px rgba(0,0,0,.35)` | x · y · 흐림 · 색. `inset` 붙이면 안쪽 그림자 |
| `rgba()` | `rgba(100,100,100,0.12)` | 마지막 값 = 투명도 (0 투명 ~ 1 불투명) |

> margin/padding 값 개수 규칙: 1개(전체) · 2개(위아래 좌우) · 4개(위 오른 아래 왼, **시계방향**)

---

## 3. float 레이아웃 (블로그 페이지 `HTML_complete.html`)

```
┌──────────── #page-wrapper (960px 가운데) ────────────┐
│ header  (h1 + h2)                                    │
│ nav     [HTML5][CSS3][JavaScript]        [검색____][검색] │  ← pull-left / pull-right
│ #content ┌── #main-section (700px, float:left) ─┐ ┌ aside ┐│
│          │ article / article                    │ │180px  ││ ← float:right
│          └───────────────────────────────────────┘ └───────┘│
│ footer                                               │
└──────────────────────────────────────────────────────┘
```

```css
.pull-left  { float: left; }
.pull-right { float: right; }

#main-section { float: left;  width: 700px; }
#main-aside   { float: right; width: 180px; }
#content      { overflow: hidden; }   /* ⭐ float 자식의 높이를 부모가 인식하게 */
```
- `float` 된 요소는 부모가 높이를 못 잡음 → 부모 높이 0 → 아래 footer가 위로 딸려 올라옴
- 해결: 부모에 **`overflow: hidden`** (또는 clearfix)

---

## 4. position & 드롭다운 메뉴

| 값 | 기준 | 원래 자리 |
|---|---|---|
| `static` | 기본값, top/left 무시 | 차지함 |
| `relative` | **자기 원래 위치** 기준으로 이동 | 차지함 (자리 유지) |
| `absolute` | **가장 가까운 position 있는 조상** 기준 | 빠짐 (떠 있음) |
| `fixed` | **브라우저 화면(viewport)** 기준, 스크롤해도 고정 | 빠짐 |

> 실습(`index.html`): 3개 div 중 `#second`에 `fixed` → 자리가 빠지면서 **세 번째 div가 위로 올라와 겹침**

**드롭다운 메뉴 = relative(부모) + absolute(자식) + :hover**
```css
.outer-menu-item { float: left; position: relative; }   /* 기준점 */

.inner-menu {
    display: none;          /* 평소엔 숨김 */
    position: absolute;     /* 부모(li) 기준으로 띄움 */
    top: 40px; left: 0;     /* 메뉴 제목 바로 아래 */
    width: 100%;
    z-index: 1000;          /* 본문보다 위에 보이게 (클수록 위) */
}

/* 부모에 마우스 올리면 → 바로 아래 자식 .inner-menu 보이기 */
.outer-menu-item:hover > .inner-menu { display: block; }
```

---

## 5. 검색바 — 모서리 일부만 둥글게 + :focus

```css
.input-search        { border-radius: 15px 0 0 15px; }   /* 왼쪽만 둥글게 */
.input-search-submit { border-radius: 0 15px 15px 0;     /* 오른쪽만 둥글게 */
                       margin-left: -1px; }               /* 테두리 겹쳐 한 덩어리처럼 */
.input-search:focus  { outline: 0; box-shadow: inset 0 1px 1px black; }  /* 클릭 시 파란 테두리 대신 */
```

---

## 6. Flexbox — 정렬 & 레이아웃 과제

```css
html, body { height: 100%; }   /* ⭐ body 높이가 있어야 세로 가운데 정렬 가능 */

body {
    display: flex;              /* 자식들을 flex item 으로 */
    flex-direction: column;     /* 주축: 세로 (기본 row = 가로) */
    justify-content: center;    /* 주축 방향 정렬 */
    align-items: center;        /* 교차축 방향 정렬 */
    gap: 10px;                  /* 아이템 사이 간격 */
}
```

| 속성 | 대상 | 자주 쓰는 값 |
|---|---|---|
| `display: flex` | 부모 | — |
| `flex-direction` | 부모 | `row`(기본) / `column` |
| `justify-content` | 부모 | **주축** 정렬: `flex-start` `center` `space-between` |
| `align-items` | 부모 | **교차축** 정렬: `stretch`(기본) `center` |
| `gap` | 부모 | 아이템 간격 |
| `flex: 1` | **자식** | 남는 공간을 비율대로 나눠 가짐 |

**레이아웃 과제 구조**
```
header (310×50)
main (flex) ┌ nav (100×200) ┐ ┌ div ─────────┐
            │               │ │ article      │
            │               │ │ article      │
            └───────────────┘ └──────────────┘
footer (310×50)
```
> ⚠️ `flex: 1`은 **부모가 flex일 때만** 효과. article의 부모 `div`는 flex가 아니라 article에 준 `flex:1`은 무시됨 (그냥 블록으로 위아래 쌓임)

---

## 7. 프로필 카드 — 원형 이미지 + hover 애니메이션

```css
.card {
    display: flex; flex-direction: column; align-items: center;
    border-radius: 20px;
    overflow: hidden;            /* 커버가 둥근 모서리 밖으로 안 삐져나오게 */
}
.cover  { height: 85px; background: #14244f url("cover.png") center / cover; }
.avatar {
    width: 95px; height: 95px;
    border-radius: 50%;          /* 정사각형 + 50% = 원 */
    object-fit: cover;           /* 비율 유지하며 꽉 채우기 (찌그러짐 X) */
    margin-top: -48px;           /* 음수 margin → 위로 끌어올려 커버에 반쯤 걸치기 */
    transition: transform 0.3s, box-shadow 0.3s;   /* 변화를 0.3초 동안 부드럽게 */
}
.avatar:hover, .avatar:focus { transform: scale(1.1); }   /* 10% 확대 */
```
```html
<img class="avatar" src="profile.png" alt="프로필 사진" tabindex="0">
```
- `transition`은 **원래 상태**에 적어야 들어갈 때·나올 때 모두 부드러움
- `tabindex="0"` : 원래 포커스 안 되는 img를 **Tab 키로 포커스 가능**하게 → `:focus` 동작

---

## 8. ⚠️ 오늘 코드에서 나온 실수 모음

| 코드 | 문제 | 수정 |
|---|---|---|
| `font-size: 32;` | 단위 없음 → 무시됨 | `32px` |
| `font-weight: 60px;` | font-weight는 px 아님 | `600` / `bold` |
| `border: #CCC;` | 스타일 빠짐 → 테두리 안 보임 | `1px solid #ccc` |
| `'sanserif'` | 철자 + 따옴표 | `sans-serif` (따옴표 X) |
| `--tect` | 변수 이름 오타 | `--text` |
| `border: px solid` | 숫자 빠짐 | `1px solid` |

---

## 🧭 전체 흐름 한눈에 보기

```
[기본 세팅]          [박스 꾸미기]              [배치]                                [인터랙션]
* 초기화        →   margin/padding/border  →  float + overflow:hidden (옛 방식)  →  :hover / :focus
:root 변수          border-radius             position (relative ↔ absolute)       transition
                    box-shadow / rgba          └ 드롭다운 메뉴 + z-index              transform: scale
                                              Flexbox (현재 표준)
                                               └ direction / justify / align / gap / flex:1
```

### 오늘 배운 것 전부 넣은 예제 (`index.html` + `style.css`)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>오늘 배운 CSS 총정리</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="page-wrapper">

        <header id="main-header">
            <h1>CSS Layout Practice</h1>
        </header>

        <!-- 네비게이션: 왼쪽 드롭다운 메뉴 + 오른쪽 검색바 -->
        <nav id="main-nav">
            <ul class="outer-menu">
                <li class="outer-menu-item">
                    <span class="menu-title">HTML5</span>
                    <ul class="inner-menu">
                        <li><a href="#">태그</a></li>
                        <li><a href="#">Form</a></li>
                    </ul>
                </li>
                <li class="outer-menu-item">
                    <span class="menu-title">CSS3</span>
                    <ul class="inner-menu">
                        <li><a href="#">선택자</a></li>
                        <li><a href="#">Flexbox</a></li>
                    </ul>
                </li>
            </ul>
            <form class="search-bar">
                <input type="text" class="input-search">
                <input type="submit" class="input-search-submit" value="검색">
            </form>
        </nav>

        <!-- 본문(왼쪽) + 사이드(오른쪽) -->
        <div id="content">
            <section id="main-section">
                <article><h2>글 제목</h2><p>본문 내용...</p></article>
                <article><h2>글 제목</h2><p>본문 내용...</p></article>
            </section>

            <aside id="main-aside">
                <!-- 프로필 카드 -->
                <div class="card">
                    <div class="cover"></div>
                    <img class="avatar" src="profile.png" alt="프로필 사진" tabindex="0">
                    <h3>EOM JUNG HYEN</h3>
                    <button>Follow</button>
                </div>
            </aside>
        </div>

        <footer id="main-footer">AI 서비스 개발자 과정 - CSS</footer>
    </div>
</body>
</html>
```

```css
/* ===================== 1. 기본 세팅 ===================== */

/* CSS 변수: :root(=html)에 선언 → 문서 전체에서 var(--이름)으로 사용 */
:root {
    --line: #c8c8c8;      /* 구분선 색 */
    --point: #f0b00a;     /* 포인트 색 */
    --radius: 15px;       /* 공통 둥근 모서리 */
    --gap: 20px;          /* 공통 간격 */
}

/* 초기화: 브라우저 기본 여백/밑줄/목록 점 제거 */
* { margin: 0; padding: 0; box-sizing: border-box; }
a  { text-decoration: none; color: inherit; }
li { list-style: none; }

/* ===================== 2. 박스 꾸미기 ===================== */

body {
    background-color: rgba(100, 100, 100, 0.12);   /* a=0.12 → 연한 회색 */
    font-family: "맑은 고딕", sans-serif;           /* 일반 글꼴 이름(sans-serif)은 따옴표 X */
}

#page-wrapper {
    width: 960px;
    margin: 40px auto;                    /* 위아래 40px, 좌우 auto → 가운데 정렬 */
    padding: 10px 20px;
    background-color: rgb(255, 251, 235);
    border-radius: var(--radius);         /* 변수 사용 */
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);   /* x y 흐림 색 */
}

#main-header { padding: 40px 50px; }

/* ===================== 3. 네비게이션 (Flexbox + position) ===================== */

#main-nav {
    display: flex;                        /* 메뉴와 검색바를 가로로 */
    justify-content: space-between;       /* 양 끝으로 벌리기 (= float left/right 역할) */
    align-items: center;                  /* 세로 가운데 */
    height: 40px;
    border-top: 1px solid var(--line);    /* 두께 스타일 색 */
    border-bottom: 1px solid var(--line);
    margin-bottom: var(--gap);
}

.outer-menu { display: flex; }            /* li 들을 가로로 나열 */

.outer-menu-item {
    position: relative;                   /* ⭐ 자식 absolute 의 기준점 */
}
.outer-menu-item:hover { background: black; color: white; }

.menu-title {
    display: block;                       /* span(인라인)을 블록으로 → 높이/패딩 적용 */
    line-height: 40px;                    /* 높이와 같게 → 글자 세로 가운데 */
    padding: 0 20px;
}

.inner-menu {
    display: none;                        /* 평소엔 숨김 */
    position: absolute;                   /* 문서 흐름에서 빠져 부모(li) 기준으로 떠 있음 */
    top: 40px; left: 0;                   /* 메뉴 제목 바로 아래 */
    width: 100%;
    background: white;
    z-index: 1000;                        /* 본문 위로 올라오게 */
    text-align: center;
}
.inner-menu a { display: block; padding: 5px 10px; color: black; }
.inner-menu a:hover { background: #181818; color: white; }

/* 부모 li 에 마우스를 올리면 → 바로 아래 자식(>) 메뉴 보이기 */
.outer-menu-item:hover > .inner-menu { display: block; }

/* 검색바: 모서리 일부만 둥글게 해서 input + 버튼을 한 덩어리처럼 */
.search-bar { display: flex; }
.input-search {
    width: 120px; height: 26px;
    padding-left: 10px;
    border: 1px solid #ccc;               /* 스타일(solid)까지 써야 보임 */
    border-radius: 15px 0 0 15px;         /* 좌상 우상 우하 좌하 → 왼쪽만 둥글게 */
}
.input-search:focus { outline: 0; box-shadow: inset 0 1px 2px black; }  /* 포커스 시 안쪽 그림자 */
.input-search-submit {
    width: 48px; height: 26px;
    border: 1px solid #ccc;
    border-radius: 0 15px 15px 0;         /* 오른쪽만 둥글게 */
    margin-left: -1px;                    /* 음수 margin → 테두리 겹치기 */
}

/* ===================== 4. 본문 레이아웃 (float 방식) ===================== */

#content { overflow: hidden; }            /* ⭐ float 자식들의 높이를 부모가 인식 */

#main-section { float: left;  width: 680px; }
#main-aside   { float: right; width: 220px; }

article {
    padding: 20px 10px;
    border-bottom: 1px solid var(--line);
}

/* ===================== 5. 프로필 카드 (Flexbox + 트랜지션) ===================== */

.card {
    display: flex;
    flex-direction: column;               /* 세로로 쌓기 */
    align-items: center;                  /* 가로 가운데 */
    gap: 8px;
    padding-bottom: 15px;
    background: white;
    border-radius: 20px;
    overflow: hidden;                     /* 커버가 둥근 모서리 밖으로 안 나가게 */
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.35);
}

.cover {
    width: 100%; height: 85px;
    background: #14244f url("cover.png") center / cover;  /* 색 이미지 위치 / 크기 */
}

.avatar {
    width: 95px; height: 95px;
    border-radius: 50%;                   /* 정사각형 + 50% = 원 */
    object-fit: cover;                    /* 비율 유지하며 원을 꽉 채움 */
    margin-top: -48px;                    /* 위로 끌어올려 커버에 반쯤 걸치기 */
    transition: transform 0.3s, box-shadow 0.3s;   /* ⭐ 원래 상태에 적어야 양방향 부드러움 */
}

.card button {
    width: 185px; height: 36px;
    border: none;
    border-radius: 18px;                  /* 높이의 절반 → 알약 모양 */
    background: var(--point);
    font-weight: bold;                    /* font-weight 는 bold / 600 (px 아님) */
    cursor: pointer;                      /* 마우스 손가락 모양 */
    transition: transform 0.3s;
}

/* 마우스 올림(hover) 또는 Tab 포커스(focus) 시 10% 확대 */
.avatar:hover, .avatar:focus,
.card button:hover, .card button:focus {
    transform: scale(1.1);
    box-shadow: 0 0 0 4px rgba(240, 176, 10, 0.5);  /* 흐림 0 + 퍼짐 4px → 링 효과 */
    outline: none;
}

#main-footer { padding: 20px; text-align: center; }
```
