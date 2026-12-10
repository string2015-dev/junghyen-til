# 261210 HTML 멀티미디어 · Form · CSS 기초 선택자 정리

## 🔑 오늘의 키워드

| 분류 | 키워드 |
|---|---|
| 멀티미디어 | `<img>` `src` `alt` `width/height` · 절대경로 vs 상대경로 (`./` `../`) · `<audio>` `<video>` `<source>` · `controls` `autoplay` `muted` `loop` `preload` `poster` · `<a>` `href` `target="_blank"` `#id` `mailto:` |
| Form | `<form>` `action` `method(get/post)` `enctype` · `<input type>` (text, password, email, tel, radio, checkbox, number, range, date, hidden, file) · `<label for>` · `name` / `value` · `<textarea>` `<select>/<option>` `<datalist>` `<button type>` · `required` `readonly` `disabled` `placeholder` `autofocus` · `<fieldset>/<legend>` |
| CSS | 규칙 `선택자 { 속성: 값; }` · 적용 3가지 (인라인 / 내부 `<style>` / 외부 `<link>`) · 선택자 `*` `p` `#id` `.class` `div p` · `color` `font-size` `text-align` `background-color` · `/* 주석 */` |

---

## 1. 이미지 & 멀티미디어

### 1-1. 이미지 `<img>`
```html
<img src="images/apple.jpg" alt="사과" width="200">
```
- `src` : **필수**, 이미지 경로
- `alt` : 대체 텍스트 → 스크린 리더가 읽어줌(웹 접근성), 이미지 깨졌을 때 대신 표시
- `width` / `height` : px(숫자만) 또는 %. **하나만 주면 비율 유지**

### 1-2. 절대경로 vs 상대경로
| 구분 | 예시 | 특징 |
|---|---|---|
| 절대경로 | `http://www.naver.com/apple.png`, `/apple.png`(루트 기준) | 위치가 고정 → 파일 옮기면 수정 필요 |
| 상대경로 | `apple.png` = `./apple.png`(같은 폴더), `../apple.png`(상위), `img/apple.png`(하위) | **현재 문서 기준** → 폴더째 옮겨도 OK |

### 1-3. 오디오 / 비디오
```html
<!-- src 속성 하나로 -->
<audio controls src="bgm.mp3"></audio>

<!-- source 여러 개 → 브라우저가 재생 가능한 것 골라 씀 -->
<video controls width="400" poster="thumb.jpg">
  <source src="movie.webm" type="video/webm">
  <source src="movie.mp4"  type="video/mp4">
</video>
```
| 속성 | 의미 |
|---|---|
| `controls` | 재생 막대(컨트롤러) 표시 ← **이게 없으면 재생 버튼이 안 보임** |
| `autoplay` | 자동 재생 (크롬/파이어폭스는 **`muted`와 같이 써야** 동작) |
| `muted` / `loop` | 음소거 / 반복 |
| `preload` | `auto`(기본) / `metadata` / `none` |
| `poster` | (video) 재생 전 표시할 이미지 |

> `controls`처럼 값 없이 이름만 쓰는 속성 = **불리언 속성** (있으면 ON)

### 1-4. 하이퍼링크 `<a>`
```html
<a href="inner.html">같은 폴더 페이지로</a>
<a href="inner.html" target="_blank">새 탭으로</a>
<a href="inner.html"><img src="apple.png" alt="사과"></a>   <!-- 이미지에 링크 -->
<a href="#apple">id가 apple인 위치로 스크롤</a>
<a href="mailto:test@gmail.com">메일 보내기</a>          <!-- tel: 도 가능 -->
```
- `target` : `_self`(기본, 현재 탭) / `_blank`(새 탭) / `_parent` / `_top`

---

## 2. HTML Form (1) — `<form>`과 `<input>`

### 2-1. `<form>` : 어디서부터 어디까지가 "제출할 양식"인지 지정
```html
<form action="/signup" method="post">
  ...입력 요소들...
  <input type="submit" value="제출하기">
</form>
```
| 속성 | 의미 |
|---|---|
| `action` | 데이터를 받을 **서버 주소(URI)** |
| `method="get"` | URL 뒤 쿼리스트링으로 전송 → `/signup?name=kim&age=20` (주소창에 보임) |
| `method="post"` | 요청 **본문(body)** 에 담아 전송 (주소창에 안 보임, 로그인/회원가입) |
| `enctype` | 전송 데이터 인코딩 방식 (아래 표) |

**enctype 3가지** (참고)
| 값 | 설명 | 용도 |
|---|---|---|
| `application/x-www-form-urlencoded` | **기본값**. `key=value&key2=value2`, 공백→`+`, 특수문자→`%16진수` | 일반 텍스트 폼 |
| `multipart/form-data` | 여러 파트로 나눠 바이너리 그대로 전송 (**post 필수**) | **파일 업로드** (`type="file"`) |
| `text/plain` | 공백만 `+`, 나머지 인코딩 X | 디버깅용, 실무 X |

> 💡 FastAPI 연결: `<input name="email">` → 서버에서 `email: str = Form()` 으로 받음. **`name`이 서버의 key** 가 된다.

### 2-2. `<label>` : 입력 필드 설명 (웹 접근성)
```html
<label for="name">이름</label>          <!-- for = input의 id -->
<input type="text" id="name" name="name">

<label>이름 <input type="text"></label>  <!-- 감싸는 방식 -->
```
→ 라벨 글자를 클릭해도 입력칸에 포커스됨

### 2-3. `<input type="...">` 주요 타입
| type | 설명 |
|---|---|
| `text` | 한 줄 텍스트 (기본값) |
| `password` / `email` / `tel` | 비밀번호(가림) / 이메일(형식 검증) / 전화번호(모바일 숫자 키패드) |
| `radio` | 여러 개 중 **1개** 선택 → **같은 `name`으로 그룹핑** 필수 |
| `checkbox` | 여러 개 중 **여러 개** 선택 → 같은 `name`, 서버에서 **배열(리스트)** 로 받음 |
| `number` / `range` | 숫자 입력 / 슬라이더 (`min` `max` `value`) |
| `date` `time` `month` `week` `datetime-local` | 날짜·시간 (`min` `max`) |
| `hidden` | 화면엔 안 보이지만 서버로 전송 (가입경로 등) |
| `file` | 파일 선택 (`accept="image/*"`로 유형 제한) |
| `submit` / `reset` / `button` / `image` | 제출 / 초기화 / 일반 버튼 / 이미지 제출버튼 |

```html
<!-- radio : name="fruit" 으로 묶여서 1개만 선택됨. 서버엔 value 값이 감 -->
<input type="radio" name="fruit" value="strawberry" id="s"><label for="s">딸기</label>
<input type="radio" name="fruit" value="grape"      id="g"><label for="g">포도</label>

<!-- checkbox : 여러 개 체크 → 서버에서 hobby=["game","music"] -->
<input type="checkbox" name="hobby" value="game">
<input type="checkbox" name="hobby" value="music">
```
> ⚠️ 화면에 보이는 글자 ≠ 서버로 가는 값. **서버로 가는 건 `name=value`**

### 2-4. 폼 공통 속성
| 속성 | 의미 |
|---|---|
| `required` | 필수 입력 |
| `readonly` | 읽기 전용 (**전송 O**) |
| `disabled` | 비활성화 (**전송 X**) |
| `placeholder` | 빈 칸일 때 안내 문구 |
| `autofocus` | 페이지 열리면 커서 위치 |
| `<fieldset>` + `<legend>` | 관련 입력들을 박스로 묶고 제목 달기 |

---

## 3. HTML Form (2) — input 외의 입력 요소

| 태그 | 설명 | 포인트 |
|---|---|---|
| `<textarea>` | **여러 줄** 입력 | `rows`(줄 수), `cols`(칸 수). 초기값은 태그 사이에 |
| `<select>` + `<option>` | 드롭다운 메뉴 | 화면엔 option 글자, 서버엔 **`value`**. `selected`로 기본 선택 |
| `<datalist>` | input에 **추천 목록** 제공 (직접 입력도 가능) | `<input list="id">` ↔ `<datalist id="id">` |
| `<button>` | 클릭 버튼 (form 밖에서도 사용) | `type="submit"`(**기본값**) / `reset` / `button`(JS용) |

```html
<select name="goods">
  <option value="10kg">사과 10kg</option>
  <option value="20kg" selected>사과 20kg</option>
</select>

<input list="flavors" name="flavor">
<datalist id="flavors">
  <option value="Chocolate"><option value="Mint">
</datalist>
```
> ⚠️ form 안의 `<button>`은 type을 안 쓰면 **submit**으로 동작 → 의도치 않은 제출 주의

---

## 4. CSS — STEP 1: CSS 기초와 선택자

### 4-1. CSS란?
- **HTML = 내용·구조(의미)**, **CSS = 모양(색·크기·배치)**
- CSS가 없어도 h1이 크고 굵은 이유 → **브라우저 기본 스타일**(user agent stylesheet)

### 4-2. 규칙(Rule)
```css
선택자 { 속성: 값; 속성: 값; }
p      { color: red; font-size: 20px; }
```
- 선택자로 **누구를** 고르고, `{}` 안에 **어떻게** 꾸밀지
- 선언 끝은 `;` (빼먹으면 다음 줄까지 무시됨)
- 단위는 붙여 쓴다: `100px` ⭕ / `100 px` ❌
- 주석: `/* 주석 */` (HTML 주석 `<!-- -->` 과 다름)

### 4-3. 적용 방법 3가지
| 방식 | 코드 | 특징 |
|---|---|---|
| 인라인 | `<p style="color:red;">` | 요소 하나에만, 재사용 X |
| 내부 | `<head>` 안 `<style> p { color:red; } </style>` | 간단한 실습용 |
| **외부** | `<head>` 안 `<link rel="stylesheet" href="style.css">` | **실무 표준**, 여러 페이지 공유 |

- `.css` 파일에는 `<style>` 태그 없이 **규칙만** 작성
- 파일이 없으면 에러 화면 없이 **그냥 적용 안 됨** → F12 Console/Network에서 404 확인

### 4-4. 선택자
| 선택자 | 예시 | 선택 대상 |
|---|---|---|
| 전체 | `*` | 모든 요소 (주로 `* { margin:0; }` 초기화용) |
| 태그 | `p` | 모든 p (범위가 넓어 디테일 X) |
| id | `#p1` | `id="p1"`인 **요소 딱 하나** |
| class | `.container` | `class="container"`인 **모든** 요소 |
| 다중 class | `class="a b"` | 띄어쓰기로 여러 class → 규칙이 **합쳐져** 적용 |
| 후손 | `div p` | div **안에 있는** 모든 p (자식·손자 모두) |
| 자식 | `div > p` | div **바로 아래** p만 |

**id vs class**
| | id (`#`) | class (`.`) |
|---|---|---|
| 개수 | 한 페이지에 **1개**(중복 X, 주민번호 같은 고유값) | **여러 요소**가 같은 값 공유 가능 |
| 한 요소에 | 1개 | 여러 개 (`class="a b"`) |
| 주 용도 | 특정 요소 구분 (`<label for>`, `<a href="#id">`, JS) | **스타일 재사용·조합** |

### 4-5. 오늘 쓴 속성
`color`(글자색) · `font-size`(글자 크기) · `text-align`(left/center/right/justify) · `background-color`(배경색)

---

## 🧭 전체 흐름 한눈에 보기

```
[HTML 콘텐츠]                [사용자 입력]                       [모양 꾸미기]
img / audio / video / a  →  form(action, method)             →  CSS
경로: 절대 vs 상대             ├ input(type, name, value)          ├ 연결: 인라인/내부/외부(link)
                              ├ label(for ↔ id)                  ├ 규칙: 선택자 { 속성: 값; }
                              ├ textarea / select / datalist     └ 선택자: * / p / #id / .class / div p
                              └ button(submit) → 서버로 name=value 전송
```

### 오늘 배운 것 전부 넣은 예제 (`index.html` + `style.css`)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>오늘 배운 것 총정리</title>

  <!-- [CSS 적용 ③ 외부] head 안에서 같은 폴더의 style.css 연결 (실무 표준) -->
  <link rel="stylesheet" href="style.css">

  <!-- [CSS 적용 ② 내부] style 태그 안에 규칙 작성 -->
  <style>
    /* 태그 선택자: 모든 h2 를 가운데 정렬 */
    h2 { text-align: center; }
  </style>
</head>
<body>

  <!-- [CSS 적용 ① 인라인] style 속성 → 이 요소 하나에만 적용 -->
  <h1 style="color: navy;">오늘 배운 것 총정리</h1>

  <!-- ================= 1. 멀티미디어 ================= -->
  <section>
    <h2 id="media">1. 이미지 & 멀티미디어</h2>

    <!-- img: src(필수, 상대경로 = 현재 문서 기준 하위폴더 images) / alt(대체 텍스트) / width만 주면 비율 유지 -->
    <img src="images/apple.jpg" alt="빨간 사과" width="200">

    <!-- audio: controls 가 있어야 재생 막대가 보임 -->
    <audio controls src="media/bgm.mp3"></audio>

    <!-- video: source 여러 개 → 브라우저가 재생 가능한 형식 선택
         autoplay 는 muted 와 함께 써야 크롬에서 동작 / poster 는 재생 전 썸네일 -->
    <video controls muted autoplay loop width="400" poster="images/thumb.jpg">
      <source src="media/movie.webm" type="video/webm">
      <source src="media/movie.mp4"  type="video/mp4">
    </video>

    <!-- a: target="_blank" 새 탭 / #id 는 같은 페이지 안 위치로 이동 -->
    <p>
      <a href="https://developer.mozilla.org" target="_blank">MDN 새 탭으로</a> |
      <a href="#signup">회원가입 폼으로 이동</a> |
      <a href="mailto:test@gmail.com">메일 보내기</a>
    </p>
  </section>

  <!-- ================= 2. Form ================= -->
  <section>
    <h2 id="signup">2. 회원가입 폼</h2>

    <!-- form
         action  : 데이터를 받을 서버 주소
         method  : post → 요청 본문에 담아 전송 (get 이면 /signup?name=..&email=.. 형태로 URL 에 붙음)
         enctype : 파일(type="file")을 보내므로 multipart/form-data (post 필수) -->
    <form action="/signup" method="post" enctype="multipart/form-data">

      <!-- fieldset + legend : 관련 입력들을 박스로 묶고 제목 달기 -->
      <fieldset>
        <legend>기본 정보</legend>

        <!-- label for="name" ↔ input id="name" 연결 (라벨 클릭 시 포커스, 웹 접근성)
             name="name" 이 서버에서 받는 key → FastAPI: name: str = Form() -->
        <label for="name">이름</label>
        <input type="text" id="name" name="name" placeholder="홍길동" required autofocus>

        <label for="pw">비밀번호</label>
        <input type="password" id="pw" name="pw" required>

        <!-- email: 형식 검증 / tel: 모바일에서 숫자 키패드 -->
        <label for="email">이메일</label>
        <input type="email" id="email" name="email" required>

        <label for="tel">전화번호</label>
        <input type="tel" id="tel" name="tel">

        <!-- number: min/max 범위 / date: 날짜 선택 -->
        <label for="age">나이</label>
        <input type="number" id="age" name="age" min="0" max="120" value="20">

        <label for="birth">생일</label>
        <input type="date" id="birth" name="birth">
      </fieldset>

      <fieldset>
        <legend>선택 정보</legend>

        <!-- radio: 같은 name="gender" 로 묶여서 1개만 선택 → 서버엔 value 값 1개 -->
        <p>성별</p>
        <input type="radio" id="m" name="gender" value="male">   <label for="m">남</label>
        <input type="radio" id="f" name="gender" value="female"> <label for="f">여</label>

        <!-- checkbox: 같은 name="hobby" 로 여러 개 선택 → 서버에서 배열(리스트)로 받음 -->
        <p>취미</p>
        <input type="checkbox" id="h1" name="hobby" value="game">  <label for="h1">게임</label>
        <input type="checkbox" id="h2" name="hobby" value="music"> <label for="h2">음악</label>

        <!-- select/option: 화면엔 "사과 20kg", 서버엔 value="20kg" / selected = 기본 선택 -->
        <label for="goods">상품</label>
        <select id="goods" name="goods">
          <option value="10kg">사과 10kg</option>
          <option value="20kg" selected>사과 20kg</option>
        </select>

        <!-- datalist: input 에 추천 목록 (직접 입력도 가능). input list ↔ datalist id 연결 -->
        <label for="flavor">좋아하는 맛</label>
        <input list="flavors" id="flavor" name="flavor">
        <datalist id="flavors">
          <option value="Chocolate">
          <option value="Mint">
        </datalist>

        <!-- range: 슬라이더 -->
        <label for="score">만족도</label>
        <input type="range" id="score" name="score" min="0" max="10" value="5">

        <!-- file: accept 로 이미지만 허용 → 그래서 form 에 enctype=multipart/form-data -->
        <label for="profile">프로필 사진</label>
        <input type="file" id="profile" name="profile" accept="image/*">

        <!-- textarea: 여러 줄 입력 (rows=줄 수, cols=칸 수) -->
        <label for="intro">자기소개</label>
        <textarea id="intro" name="intro" rows="5" cols="33"></textarea>

        <!-- hidden: 화면엔 안 보이지만 서버로 source=google 전송 -->
        <input type="hidden" name="source" value="google">

        <!-- readonly: 수정 불가지만 전송 O / disabled: 비활성 + 전송 X -->
        <input type="text" name="grade" value="일반회원" readonly>
        <input type="text" name="memo"  value="전송 안 됨" disabled>
      </fieldset>

      <!-- button type: submit(기본, 제출) / reset(초기값으로) / button(기능 없음, JS용) -->
      <button type="submit" class="btn btn-primary">가입하기</button>
      <button type="reset"  class="btn">초기화</button>
    </form>
  </section>

  <!-- ================= 3. CSS 선택자 실습용 ================= -->
  <section>
    <h2>3. CSS 선택자</h2>
    <!-- id: 페이지에서 딱 하나 → #notice 로 선택 -->
    <p id="notice">id 선택자 → 이 문단 하나만</p>
    <!-- class: 여러 요소 공유 + 한 요소에 여러 개 (띄어쓰기) -->
    <p class="red">class 하나 → 빨간 글자</p>
    <p class="red bg">class 두 개 → 빨간 글자 + 배경색 (규칙 합쳐짐)</p>

    <div class="box">
      <p>div 안의 p (자식) → 후손 선택자에 걸림</p>
      <div><p>div 안의 div 안의 p (손자) → 후손이라 걸림</p></div>
    </div>
    <p>div 밖의 p → 안 걸림</p>
  </section>

</body>
</html>
```

```css
/* style.css — .css 파일엔 <style> 태그 없이 규칙만 작성 */
/* 규칙 = 선택자 { 속성: 값; }   각 선언 끝에 ; 필수, 단위는 붙여서(16px) */

/* 전체 선택자 * : 모든 요소의 기본 여백 초기화 (범위가 넓으니 이런 용도로만) */
* {
  margin: 0;
}

/* 태그 선택자 : 모든 p / 모든 label */
p {
  font-size: 16px;      /* 글자 크기 */
}
label {
  font-size: 14px;
}

/* id 선택자 # : id="notice" 요소 딱 하나 */
#notice {
  color: blue;
  text-align: center;   /* 글자 가운데 정렬 */
}

/* class 선택자 . : class="red" 가진 모든 요소 */
.red {
  color: red;
}
/* class="red bg" 처럼 두 개 가진 요소는 .red + .bg 규칙이 합쳐져 적용 */
.bg {
  background-color: cadetblue;
}

/* 후손 선택자 (공백) : .box 안에 있는 모든 p (자식, 손자 모두) */
.box p {
  color: green;
}
/* 참고) .box > p 로 쓰면 바로 아래 자식 p 만 선택 */

/* 다중 class 로 버튼 스타일 조합 : 모든 버튼 공통(.btn) + 강조 버튼(.btn-primary) */
.btn {
  font-size: 16px;
}
.btn-primary {
  color: white;
  background-color: navy;
}
```
