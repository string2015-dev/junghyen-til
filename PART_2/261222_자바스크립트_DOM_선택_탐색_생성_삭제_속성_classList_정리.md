# 261222 자바스크립트 DOM — 개념 · 선택 · 탐색 · 생성/삭제 · 속성 · classList 정리

> 흐름: DOM이란? → 요소 **선택** → 여러 개 **반복** → live / static → 트리 **탐색** → **생성·삽입·삭제** → 속성 · 클래스 → Node vs Element
> ✍️ 표시(6 ~ 8번)와 `07 ~ 09` 폴더는 문제만 있고 답이 비어 있어서, 문제에 맞는 풀이를 채워 정리했다.

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| DOM | 브라우저가 HTML을 **객체 트리**로 바꿔 메모리에 올린 것. JS는 이걸 조작한다 |
| 파싱 | HTML 문자열 → 토큰 → 노드 → 트리 |
| `getElementById` | id로 **하나** 선택 (없으면 `null`) |
| `querySelector` / `querySelectorAll` | CSS 선택자로 **첫 번째 하나** / **전부** 선택 |
| `textContent` / `innerHTML` | 글자 그대로 넣기 / HTML로 해석해서 넣기 |
| `style.속성` | 인라인 스타일 변경 (`background-color` → `backgroundColor`) |
| `addEventListener` | 클릭 등 사건이 생기면 실행할 함수 등록 |
| HTMLCollection | `getElementsBy...` 결과. **live**(실시간), `forEach` 없음 |
| NodeList | `querySelectorAll` 결과. **static**(고정), `forEach` 있음 |
| `Array.from()` | 유사 배열을 진짜 배열로 복사 |
| `parentNode` / `children` / `previousElementSibling` | 부모 / 자식 요소들 / 앞 형제 |
| `createElement` | 새 요소 만들기 (붙이기 전에는 화면에 안 보임) |
| `append` / `prepend` / `insertBefore` | 맨 뒤 / 맨 앞 / 특정 요소 앞 |
| `DocumentFragment` | 여러 요소를 모았다가 한 번에 붙이는 임시 상자 |
| `remove` / `replaceChild` | 삭제 / 교체 |
| attribute / property | HTML에 적힌 **초기값** / DOM 객체의 **현재값** |
| `classList` | 클래스 `add` · `remove` · `toggle` · `contains` |
| Node / Element | 텍스트·주석까지 포함한 모든 노드 / 태그만 |
| XSS | 사용자가 입력한 코드가 페이지에서 실행되는 공격 |

---

## 1. DOM이란?

HTML은 구조만 적힌 문서라 스스로 반응하지 못한다. JS는 HTML **파일**을 고치는 것이 아니라, 브라우저가 메모리에 만든 **DOM 객체**를 고친다.

| | 역할 | 비유 |
|---|---|---|
| HTML | 문서 구조 | 설계도 |
| DOM | HTML을 객체로 바꿔 JS와 연결 | 실제 건물 |
| JavaScript | DOM을 찾고, 바꾸고, 이벤트에 반응 | 건물을 움직이는 시스템 |

**브라우저가 HTML을 해석하는 순서**

```text
HTML 문자열 → 토큰(<h1>, </h1>) → 노드 객체(HTMLHeadingElement) → 부모-자식 트리(DOM)
```

```text
Document
 └── html
      ├── head
      └── body
           └── h1              ← 요소 노드   (nodeType 1)
                └── "안녕하세요"  ← 텍스트 노드 (nodeType 3)
```

- `<h1>안녕하세요</h1>` 하나도 **요소 노드 + 텍스트 노드** 2개가 된다.
- `console.dir(document.body)` 로 객체의 속성을 직접 볼 수 있다.
- 상속 관계: `HTMLHeadingElement → HTMLElement → Element → Node → EventTarget`

---

## 2. 요소 선택하고 바꾸기 (01 ~ 05, 09)

### 2-1. 기본 패턴: 찾는다 → 이벤트를 건다 → 바꾼다

```js
const input  = document.getElementById('userInput');
const btn    = document.getElementById('submitBtn');
const output = document.getElementById('output');

btn.addEventListener('click', () => {
  output.textContent = input.value;        // 글자 변경
  output.style.backgroundColor = 'blue';   // 스타일 변경 (style을 꼭 거친다)
});
```

### 2-2. 선택 메서드 비교

| 메서드 | 개수 | 반환 | 없을 때 |
|---|---|---|---|
| `getElementById('id')` | 1개 | 요소 | `null` |
| `querySelector('CSS')` | 첫 1개 | 요소 | `null` |
| `querySelectorAll('CSS')` | 전부 | NodeList | 빈 목록 (`length` 0) |
| `getElementsByClassName('a')` | 전부 | HTMLCollection | 빈 목록 |
| `getElementsByTagName('p')` | 전부 | HTMLCollection | 빈 목록 |

> id가 없어도 class, 태그, CSS 선택자로 찾을 수 있다.
> 하나를 찾을 때는 `if (el !== null)`, 여러 개를 찾을 때는 `if (list.length === 0)` 으로 확인한다.

### 2-3. 자주 쓰는 CSS 선택자

| 선택자 | 의미 |
|---|---|
| `#box span` | `#box` **안의** span |
| `.tag.hot` | 두 클래스를 **모두** 가진 요소 (붙여 쓴다) |
| `input[type="text"]` | 속성으로 찾기 |
| `li:nth-of-type(even)` | 짝수 번째 li |

`document` 대신 요소에서 부르면 그 안에서만 찾는다: `menu.querySelector('a')`

---

## 3. 여러 요소 반복하기 (02, 03, 05, 10)

```js
// NodeList → forEach
document.querySelectorAll('p').forEach((p, i) => {
  p.textContent = `${i + 1}. ${p.textContent}`;
});

// HTMLCollection → forEach가 없으므로 for 또는 for...of
const items = document.getElementsByClassName('item');
for (const el of items) el.style.color = 'red';
```

| 반복문 | 꺼내는 것 | 쓰는 곳 |
|---|---|---|
| `for...of` | **값** | 배열, NodeList, HTMLCollection |
| `for...in` | **키 이름** | 일반 객체 `{ }` |
| `for...of` + `Object.entries(obj)` | `[키, 값]` | 일반 객체를 of로 돌릴 때 |

```js
const user = { name: '서동재', major: 'com' };
for (const key in user) console.log(key, user[key]);
for (const [key, value] of Object.entries(user)) console.log(key, value);
```

> 일반 객체에 `for...of` 를 바로 쓰면 TypeError가 난다.

---

## 4. HTMLCollection vs NodeList (06 ~ 08)

| | HTMLCollection | NodeList (`querySelectorAll`) |
|---|---|---|
| DOM이 바뀌면 | **자동 반영 (live)** | **그대로 (static)** |
| 비유 | 실시간 영상 | 찍어 둔 사진 |
| `forEach` | ❌ | ⭕ |

```js
const live  = document.getElementsByTagName('p');   // p가 2개인 상태
const fixed = document.querySelectorAll('p');

const newP = document.createElement('p');
document.body.appendChild(newP);

console.log(live.length, fixed.length);             // 3 2
```

> ⚠️ **예외**: `childNodes` 는 NodeList지만 **live** 다.
> static은 "목록"만 고정이다. 목록 안의 요소는 진짜 DOM 요소라서, 내용이 바뀌면 바뀐 내용이 보인다.

### 반복 중 삭제 함정

```js
const list = document.getElementsByTagName('li');   // 철수, 지민, 영희
for (let i = 0; i < list.length; i++) list[i].remove();   // 지민이 남는다!
```

```text
i=0 : 철수 삭제 → [지민, 영희]  (지민이 0번으로 당겨짐)
i=1 : 영희 삭제 → [지민]
i=2 : length가 1이라 종료
```

| 해결 방법 | 코드 |
|---|---|
| 배열로 복사 | `Array.from(list).forEach(li => li.remove())` |
| 뒤에서부터 | `for (let i = list.length - 1; i >= 0; i--) list[i].remove()` |
| 0번만 계속 | `while (list.length > 0) list[0].remove()` |
| static 사용 | `document.querySelectorAll('li').forEach(li => li.remove())` |

---

## 5. DOM 트리 탐색 (10)

| 방향 | 요소만 | 텍스트·주석 포함 |
|---|---|---|
| 부모 | `parentElement` | `parentNode` |
| 자식 전체 | `children` | `childNodes` |
| 첫 자식 | `firstElementChild` | `firstChild` |
| 앞 형제 | `previousElementSibling` | `previousSibling` |
| 뒤 형제 | `nextElementSibling` | `nextSibling` |

**클릭한 카드만 바꾸기**: 버튼 → 부모 카드 → 그 카드 안의 이미지

```js
document.querySelectorAll('.card button').forEach(btn => {
  btn.addEventListener('click', () => {
    const card = btn.parentNode;                 // 내 카드로 올라가서
    card.querySelector('img').src = 'new.jpg';   // 그 안에서만 찾는다
  });
});
```

---

## 6. 요소 생성 · 삽입 · 삭제 (11, 12 ✍️, 13 ✍️)

### 6-1. 만들기 → 채우기 → 붙이기

```js
const li = document.createElement('li');   // 1. 만들기 (아직 화면에 없음)
li.textContent = 'Contact';                // 2. 채우기
menu.appendChild(li);                      // 3. 붙이기 (화면에 나타남)
```

| 하고 싶은 것 | 코드 |
|---|---|
| 맨 뒤 | `ul.appendChild(li)` / `ul.append('글자', li)` (글자·여러 개 가능) |
| 맨 앞 | `ul.prepend(li)` |
| 특정 요소 앞 | `ul.insertBefore(새것, 기준)` |
| HTML 문자열로 | `el.insertAdjacentHTML('beforeend', '<p>끝</p>')` |
| 삭제 | `li.remove()` / `ul.removeChild(li)` |
| 교체 | `ul.replaceChild(새것, 옛것)` |

```text
insertAdjacentHTML 위치
  beforebegin
  <div>  afterbegin  본문  beforeend  </div>
  afterend
```

> `removeChild(null)` 은 에러가 난다 → `if (el) el.remove();` 또는 `el?.remove();`

### 6-2. DocumentFragment

```js
const fragment = document.createDocumentFragment();
for (let i = 1; i <= 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  fragment.appendChild(li);     // 아직 화면 DOM은 안 바뀜
}
menu.appendChild(fragment);     // 실제 DOM에는 한 번만 붙임
```

> 바로 붙이면 화면의 DOM을 1000번, Fragment는 1번 변경한다.
> 화면은 두 방법 모두 반복문이 끝난 뒤 그려진다. 눈에 보이는 순서가 아니라 **DOM 변경 횟수**의 차이다.

### 6-3. 사용자 입력은 `textContent` 로 (XSS 방지)

```js
output.innerHTML   = input.value;   // ❌ <img src=x onerror=...> 의 코드가 실행됨
output.textContent = input.value;   // ✅ 글자 그대로 보임
```

`insertAdjacentHTML` 도 HTML로 해석하므로 사용자 입력을 그대로 넣으면 안 된다.

---

## 7. 속성(attribute) vs 프로퍼티(property) · 클래스 (14 ✍️, 15 ✍️)

`<input value="초기값">` 에 사용자가 "직접 입력" 을 타이핑하면:

| 읽는 방법 | 결과 | 의미 |
|---|---|---|
| `input.getAttribute('value')` | `초기값` | HTML에 적힌 처음 값 |
| `input.value` | `직접 입력` | 지금 화면의 값 |

- 체크박스: `setAttribute('checked', false)` 로는 **안 꺼진다**. 속성은 값과 상관없이 "있기만 하면" 체크로 본다.
- 끄려면 `checkbox.checked = false`
- **결론: 폼의 현재 상태는 `.value`, `.checked` 로 읽고 바꾼다.**

### classList

```js
el.className = 'box highlight';          // 클래스 전체를 통째로 교체
el.classList.add('selected');            // 추가
el.classList.remove('selected');         // 제거
el.classList.toggle('dark-mode');        // 있으면 빼고 없으면 넣기
el.classList.contains('active');         // 있는지 확인 (true / false)
```

> 스타일이 여러 개면 `style` 을 하나씩 바꾸기보다 **CSS에 클래스를 만들고 `classList` 로 붙였다 떼는 것**이 좋다. 디자인은 CSS, 동작은 JS로 나뉘어 고치기 쉽다.
> 단순한 마우스 오버 강조는 JS 없이 CSS `:hover` 로 충분하다.

---

## 8. Node vs Element (16 ✍️)

```html
<ul id="menu">
  <li>Home</li>
  <li>About</li>
</ul>
```

```text
childNodes = [공백, li, 공백, li, 공백]  → 5개
children   = [li, li]                  → 2개
```

| 노드 | nodeType | nodeName | nodeValue |
|---|---|---|---|
| 요소 | 1 | `LI` | `null` |
| 텍스트 (줄바꿈·공백 포함) | 3 | `#text` | 글자 내용 |
| 주석 | 8 | `#comment` | 주석 내용 |

```js
for (const node of menu.childNodes) {
  if (node.nodeType !== Node.ELEMENT_NODE) continue;   // 텍스트에는 classList가 없어서 건너뛴다
  node.classList.add('highlight');
}
```

> 요소만 필요하면 처음부터 `children` 을 쓰는 것이 간단하다.

---

## 9. 실습 코드에서 주의할 점

| 상황 | 이유와 해결 |
|---|---|
| `변수.background = 'red'` 가 안 먹음 | `변수.style.background` 로 써야 한다 |
| `newDiv.style.backgroud` (06-문제06) | 오타(`background`). **에러 없이 무시**되어 색이 안 바뀐다 |
| `const x = querySelectorAll(...).forEach(...)` | `forEach` 는 반환값이 없어 `x` 는 `undefined`. 선택과 반복을 나눠 쓴다 |
| 번호가 `1. 1. 첫 줄` 로 두 번 나옴 (02-문제03) | CSS `counter` 와 JS `prepend` 를 동시에 적용했다. 하나만 쓴다 |
| `childNodes` 가 5개가 아니라 11개 (10-문제05) | `<ul>` 안에 적은 **주석도 노드**다. 주석을 지우면 5개 |

---

## 10. 오늘 배운 전체 흐름 한눈에 보기

`.html` 파일로 저장해 브라우저로 열고 F12 → Console을 확인한다. (`old.jpg`, `new.jpg` 는 `10_DOM_트리_탐색` 폴더에 있다)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>DOM 전체 흐름</title>
  <style>
    .dark   { background: #222; color: #eee; }
    .active { color: red; font-weight: bold; }
  </style>
</head>
<body>
  <h1 id="title">환영합니다!</h1>
  <h2 id="clock">00:00:00</h2>
  <button id="modeBtn">다크 모드</button>

  <ul id="menu">
    <li>Home</li>
    <li>About</li>
  </ul>
  <input id="userInput" value="초기값" />
  <button id="addBtn">메뉴 추가</button>

  <div class="card"><img src="old.jpg" alt="카드 1" /><button>변경</button></div>
  <div class="card"><img src="old.jpg" alt="카드 2" /><button>변경</button></div>

  <div id="box"></div>
  <button id="startBtn">시작</button>

  <script>
    // ===== [1] 선택 → 변경 : 모든 DOM 작업의 기본 =====
    const title = document.getElementById('title');    // id로 하나 선택
    title.textContent = 'DOM 공부를 시작합니다!';          // 글자 변경 (HTML 파일은 그대로)
    title.style.color = 'royalblue';                   // 스타일은 style을 거쳐서 변경

    const none = document.querySelector('.none');      // 없는 요소 → null
    if (none === null) console.log('선택 실패: 해당 요소가 없습니다.');

    // ===== [2] 타이머 : 1초마다 화면 갱신 =====
    const clock = document.getElementById('clock');
    function updateTime() {
      const now = new Date();
      const two = n => String(n).padStart(2, '0');     // 9 → '09'
      clock.textContent = `${two(now.getHours())}:${two(now.getMinutes())}:${two(now.getSeconds())}`;
    }
    updateTime();                                      // 처음 한 번 바로 실행
    setInterval(updateTime, 1000);                     // 그다음 1초마다 반복

    // ===== [3] 이벤트 + classList : 클릭할 때마다 클래스를 붙였다 뗀다 =====
    document.getElementById('modeBtn').addEventListener('click', () => {
      document.body.classList.toggle('dark');
      console.log('다크 모드 :', document.body.classList.contains('dark'));
    });

    // ===== [4] Node vs Element : 줄바꿈도 텍스트 노드다 =====
    const menu = document.getElementById('menu');
    console.log(menu.childNodes.length, menu.children.length);   // 5 2

    // ===== [5] live vs static : 추가하기 "전에" 둘 다 잡아 둔다 =====
    const live  = menu.getElementsByTagName('li');     // HTMLCollection : 실시간 영상
    const fixed = menu.querySelectorAll('li');         // NodeList       : 사진

    // ===== [6] 생성 → 채우기 → 붙이기 =====
    const contact = document.createElement('li');      // 만들기 (아직 화면에 없음)
    contact.textContent = 'Contact';                   // 채우기
    menu.appendChild(contact);                         // 맨 뒤에 붙이기

    const news = document.createElement('li');
    news.textContent = 'News';
    menu.prepend(news);                                // 맨 앞에 붙이기
    console.log(live.length, fixed.length);            // 4 2 ← live만 늘어남

    // ===== [7] Fragment : 모아서 한 번에 붙이기 =====
    const fragment = document.createDocumentFragment();
    for (let i = 1; i <= 3; i++) {
      const li = document.createElement('li');
      li.className = 'temp';
      li.textContent = `임시 ${i}`;
      fragment.appendChild(li);                        // 아직 화면 DOM은 안 바뀜
    }
    menu.appendChild(fragment);                        // 여기서 한 번만 변경
    console.log(live.length);                          // 7

    // ===== [8] 안전한 삭제 : live 목록은 배열로 복사한 뒤 지운다 =====
    const temps = document.getElementsByClassName('temp');
    Array.from(temps).forEach(li => li.remove());      // 복사본이라 인덱스가 안 밀린다
    console.log(live.length, temps.length);            // 4 0

    // ===== [9] 반복 : 요소 목록은 for...of, 일반 객체는 for...in =====
    for (const li of menu.children) console.log(li.tagName, li.textContent);
    const user = { name: '서동재', major: 'com' };
    for (const key in user) console.log(key, user[key]);

    // ===== [10] 입력값 추가 : 속성 vs 프로퍼티 + XSS 방지 =====
    const input = document.getElementById('userInput');
    document.getElementById('addBtn').addEventListener('click', () => {
      console.log('처음 값 :', input.getAttribute('value'));   // 항상 '초기값'
      console.log('현재 값 :', input.value);                   // 지금 입력된 값
      const li = document.createElement('li');
      li.textContent = input.value;                    // innerHTML이 아니라 textContent → 안전
      li.classList.add('active');
      menu.append(li);
    });

    // ===== [11] 트리 탐색 : 클릭한 버튼과 같은 카드의 이미지만 변경 =====
    document.querySelectorAll('.card button').forEach(btn => {
      btn.addEventListener('click', () => {
        const card = btn.parentNode;                   // 부모(카드)로 올라가서
        card.querySelector('img').src = 'new.jpg';     // 그 안에서만 찾는다
      });
    });

    // ===== [12] 교체 : 로딩 메시지 → 2초 뒤 완료 메시지 =====
    const box = document.getElementById('box');
    document.getElementById('startBtn').addEventListener('click', () => {
      const loading = document.createElement('p');
      loading.textContent = '로딩 중...';
      box.replaceChildren(loading);                    // 기존 내용을 비우고 넣기

      setTimeout(() => {
        const done = document.createElement('p');
        done.textContent = '완료되었습니다!';
        if (loading.parentNode === box) {              // 아직 남아 있을 때만 교체
          box.replaceChild(done, loading);             // (새것, 옛것) 순서
        }
      }, 2000);
    });
  </script>
</body>
</html>
```
