# 자바스크립트 콜백 함수 ② — 이벤트 리스너 · 비동기 콜백 · Promise 정리

> 08_event_listener_callback.html 의 TODO 2부터 → 09_async_callback.html → 실무 시나리오(배달 앱) 순서로 진행

---

## 📌 오늘의 키워드

| 분류 | 키워드 |
|---|---|
| 개념 | GUI · CLI · 이벤트 드리븐 · DOM 객체 · id |
| DOM 선택 | `getElementById` · `querySelector` · `querySelectorAll` |
| 이벤트 | `addEventListener` · 이벤트 객체 `e` · `e.target` · `input` / `submit` / `click` · `preventDefault` |
| DOM 조작 | `createElement` · `innerHTML` vs `textContent` · `appendChild` · `classList.toggle` · `closest` · `remove` |
| 이벤트 심화 | 이벤트 위임 · 버블링 · `{ once: true }` · 이름 있는 콜백 |
| 비동기 원리 | 콜 스택 · Web API · 태스크 큐 · 이벤트 루프 · `setTimeout` |
| 비동기 패턴 | 에러 우선 콜백 `(err, data)` · 콜백 지옥 · `Promise` (`resolve` / `reject`) · `promisify` · `async` / `await` · `try` / `catch` · `Promise.all` |
| 기타 | `trim()` · 스프레드 `{ ...obj }` · `toLocaleString('ko-KR')` |

---

## 0. 먼저 알아둘 개념

### GUI vs CLI
| | GUI (Graphical User Interface) | CLI (Command-Line Interface) |
|---|---|---|
| 조작 | 창 · 버튼 · 아이콘을 마우스/터치로 | 터미널에 텍스트 명령어 입력 |
| 장점 | **직관성** — 초보자도 쉽게 사용 | **속도 · 자동화** — 가볍고, 스크립트로 묶어 배포·서버 관리 자동화 |
| 종류 | 네이티브(OS 위젯) · 웹 기반(HTML/CSS/JS, 크로스 플랫폼) · 크로스 플랫폼 프레임워크(Flutter, React Native, Qt) | 유닉스/리눅스 셸(Bash, Zsh — `ls`, `cd`) · 윈도우(cmd, PowerShell — 객체 단위 처리) |

### 이벤트 드리븐 (Event-Driven, 사건 주도)
- 프로그램이 **정해진 순서대로**가 아니라 **이벤트가 발생할 때 등록된 처리기(콜백)가 반응**하며 동작하는 구조
- 이유 : 사용자 입력 · 외부 요청이 **언제 올지 모를 때** 불필요한 대기를 줄이고, 컴포넌트 간 결합도를 낮춤
- 웹 브라우저(GUI) = 대표적인 이벤트 드리븐 환경 → 오늘 배운 `addEventListener` 가 바로 그 처리기 등록

### HTML 태그 = 객체
```html
<textarea id="memo" placeholder="메모를 입력하세요"></textarea>
```
- 태그는 **설계도(class)** 같은 것 → 브라우저가 읽어 들일 때 **객체로 실체화**(DOM 객체)
- 같은 종류 객체를 구분하려고 `id` 를 준다 → JS 는 `document.getElementById('memo')` 로 그 객체를 꺼내 다룬다
- **JavaScript 는 객체를 다루는 것**
- `querySelector('CSS선택자')` : 조건에 맞는 **첫 번째** 요소 반환 / `querySelectorAll` : 모두(NodeList)
- 📚 학습 사이트 : w3schools.com (수업 자료도 이를 바탕으로 구성)

---

## 1. 이벤트 리스너 기본 구조

```js
요소.addEventListener('이벤트이름', 콜백함수, 옵션);
```
- **등록은 지금**(페이지 열릴 때 1번), **실행은 이벤트가 일어날 때 브라우저가** 호출
- 콜백은 이벤트 객체 `e` 를 받는다 → `e.target`(실제 이벤트가 난 요소), `e.preventDefault()`(기본 동작 막기)
- ⚠️ `addEventListener('click', handle())` ← 괄호를 붙이면 **지금 바로 실행**되고 그 반환값(`undefined`)이 등록됨 → 클릭해도 아무 일 없음

---

## 2. 글자 수 세기 — `input` 이벤트 (TODO 2)

```js
const memo  = document.getElementById('memo');
const chars = document.getElementById('chars');

memo.addEventListener('input', e => {             // 글자 하나 칠 때마다 호출
    const len = e.target.value.length;            // e.target = memo
    chars.textContent = len + ' / 100자';
    chars.classList.toggle('over', len > 100);    // 조건이 true 면 class 추가, false 면 제거
});
```
- `classList.toggle(클래스, 조건)` : if/else 없이 클래스 on/off
- 수업 응용 : 100자 초과 시 `e.target.value = e.target.value.slice(0, 100)` 으로 잘라내기도 가능

---

## 3. 할 일 개수 — 함수 분리 (TODO 3)

```js
const todoList = document.getElementById('todo-list');

function updateCount() {
    const n = todoList.querySelectorAll('li').length;    // 현재 li 개수를 매번 직접 셈
    document.getElementById('todo-count').textContent = '남은 할 일 : ' + n + '개';
}
```
- 추가 · 삭제 **양쪽에서 재사용**하려고 함수로 분리 → 카운트 변수를 따로 관리할 필요 없음

---

## 4. 할 일 추가 — `submit` + `preventDefault` (TODO 4)

```js
const todoForm  = document.getElementById('todo-form');
const todoInput = document.getElementById('todo-input');

todoForm.addEventListener('submit', e => {
    e.preventDefault();                       // form 제출 시 새로고침(기본 동작) 막기
    const text = todoInput.value.trim();      // 앞뒤 공백 제거
    if (text === '') return;                  // 빈 값이면 무시

    const li = document.createElement('li');
    li.innerHTML = '<span></span> <button class="del">삭제</button>';  // 구조는 innerHTML
    li.querySelector('span').textContent = text;                        // 사용자 입력은 textContent
    todoList.appendChild(li);

    todoInput.value = '';
    updateCount();
});
```
- `button` 클릭이 아니라 **form 의 submit** 에 걸면 Enter 키로도 추가됨
- 사용자 입력을 `innerHTML` 에 넣으면 `<script>` 등이 HTML 로 해석될 위험 → **입력값은 `textContent`**

---

## 5. 이벤트 위임 (TODO 5)

```js
todoList.addEventListener('click', e => {          // 부모 ul 에 리스너 1개만
    if (e.target.classList.contains('del')) {      // 실제로 누른 게 삭제 버튼인가?
        e.target.closest('li').remove();           // 가장 가까운 조상 li 삭제
        updateCount();
    }
});
```
- **버블링** : 자식에서 난 이벤트가 부모로 전파됨 → 부모 하나에서 처리 가능
- 장점 : ① **나중에 추가된** li 의 버튼도 자동 처리 ② 할 일이 1,000개여도 리스너는 **1개** (버튼마다 달면 1,000개 → 메모리 낭비, 추가할 때마다 등록 필요)

---

## 6. 한 번만 실행 — `{ once: true }` (TODO 6)

```js
function handleOnce() {                                  // 이름 있는 콜백
    document.getElementById('once-msg').textContent = '첫 클릭만 기록됩니다 ✔';
    console.log('첫 클릭');
}
document.getElementById('once-btn').addEventListener('click', handleOnce, { once: true });
```
- 첫 실행 후 리스너가 **자동 제거** → 여러 번 눌러도 1번만 기록
- 이름 있는 함수 → 재사용 · `removeEventListener` 가능

---

## 7. 비동기와 이벤트 루프 (09 part1)

```js
console.log('A');
setTimeout(() => console.log('B'), 0);   // 0ms 인데도…
console.log('C');
// 출력 : A → C → B
```

| 구성 요소 | 역할 |
|---|---|
| **콜 스택** | 지금 실행 중인 함수가 쌓이는 곳 |
| **Web API** | 브라우저가 타이머 · 이벤트를 맡아 두는 곳 (`setTimeout` 콜백은 여기로) |
| **태스크 큐** | 시간이 다 된 콜백이 줄 서서 기다리는 곳 |
| **이벤트 루프** | 콜 스택이 **비면** 큐의 콜백을 하나씩 스택으로 옮김 |

- `setTimeout` = **비동기 함수** : 콜백을 맡기고 **바로 return(끝)** → 돌려줄 결과가 없음
- 결과는 **콜백 함수가 나중에 처리** → 0ms 라도 "현재 코드가 모두 끝난 뒤" 실행

---

## 8. 에러 우선 콜백 `(err, data)` (09 part2)

```js
function getUser(id, callback) {
    setTimeout(() => {
        const user = users[id];
        if (!user) {
            callback(new Error('없는 회원입니다 (id: ' + id + ')'));   // 실패 : 1번째 인자에 Error
            return;                                                     // 아래 코드 실행 막기
        }
        callback(null, user);                                           // 성공 : 1번째 인자 null
    }, 300);
}

const printUser = (err, user) => {         // 같은 처리면 콜백 1개를 재사용
    if (err) { console.log('오류 : ' + err.message); return; }
    console.log('회원 : ' + user.name + ' (' + user.grade + ')');
};
getUser(1, printUser);
getUser(99, printUser);
```
- 🤔 `getUser` 안에서 `return user` 하면 `const u = getUser(1)` 로 받을 수 있나? → **❌ `undefined`**. `return` 은 setTimeout 콜백의 return 일 뿐이고, `getUser` 는 이미 끝난 뒤 → **비동기 결과는 콜백(또는 Promise)으로만** 받는다

---

## 9. 콜백 지옥 (09 part3)

```js
checkStock('키보드', (err, order) => {
    if (err) { console.log('주문 실패 : ' + err.message); return; }
    pay(order, (err, paid) => {
        if (err) { ...; return; }
        ship(paid, (err, shipped) => {
            if (err) { ...; return; }
            console.log('주문 처리 끝 (콜백 중첩)');
        });
    });
});
```
- 순서가 필요한 비동기 작업을 이으면 **단계마다 한 칸씩 깊어짐** = callback hell
- 문제 : ① 가독성 ↓ 유지관리 어려움 ② **에러 처리를 단계마다 반복** ③ 단계 추가/순서 변경이 어려움
- `pay` · `ship` 은 `{ ...order, paid: true }` 로 **원본을 바꾸지 않고 복사 + 속성 추가**

---

## 10. Promise + async/await (09 part4)

### promisify — 콜백 함수를 Promise 함수로
```js
function promisify(fn) {                        // 함수를 받아 새 함수를 돌려주는 고차 함수
    return (arg) => new Promise((resolve, reject) =>
        fn(arg, (err, data) => err ? reject(err) : resolve(data))   // err → reject, data → resolve
    );
}
const checkStockP = promisify(checkStock);
const payP        = promisify(pay);
const shipP       = promisify(ship);
```

### async / await + try / catch
```js
async function orderFlow(item) {
    try {
        const order = await checkStockP(item);   // 결과가 올 때까지 기다렸다가 다음 줄
        const paid  = await payP(order);
        await shipP(paid);
        console.log('주문 처리 끝 (async/await)');
    } catch (err) {                              // 어느 단계에서 실패하든 여기 한 곳에서
        console.log('주문 실패 : ' + err.message);
    }
}
```
- **위에서 아래로 읽는 순서 = 실행 순서**, 에러 처리는 `catch` 한 곳
- 🤔 '포장' 단계 추가는 어디가 쉬울까? → **async/await** : `await packP(paid);` 한 줄 추가. 콜백 방식은 중첩을 한 겹 더 파고 들여쓰기 전체를 고쳐야 함

---

## 11. 실무 시나리오 — 배달 앱 "한끼배달" (실습 과제 포인트)

09 내용을 4단계 주문 흐름(장바구니 → 쿠폰 → 결제 → 라이더)으로 확장 + `Promise.all` 추가

| part | 핵심 포인트 |
|---|---|
| 1 | 코드 순서 `1 → 타이머100 → 타이머0 → 2` 지만 출력은 **1 → 2 → 3(0ms) → 4(100ms)**. 동기 코드 먼저, 타이머는 시간이 짧은 것부터 |
| 2 | 실패 조건 검사 순서 : **가게 없음 먼저** → 그다음 `open` 검사 (반대로 하면 `undefined.open` → TypeError). 실패 콜백 후 `return` |
| 3 | `applyCoupon` 에서 쿠폰 없음 검사는 `!coupons[code]` ❌ (0원 할인 쿠폰도 실패 처리됨, 0 은 falsy) → `coupons[code] === undefined` 또는 `!(code in coupons)` ✅ |
| 4 | 실패 2건이 멈추는 단계 : 라면(4,500원) → **1단계** 장바구니, FREE9999 → **2단계** 쿠폰 |
| 5 | `Promise.all` 로 동시 요청 |

### Promise.all — 서로 기다릴 필요 없는 요청은 동시에
```js
const start = Date.now();
const [shop, menu, review] = await Promise.all([      // 배열에는 "함수 호출 결과(Promise)"를 넣는다
    getRestaurantP('R1'), getMenuP('R1'), getReviewP('R1')
]);
console.log('소요 시간 : 약 ' + Math.round((Date.now() - start) / 100) * 100 + 'ms');  // 약 300ms
```
- `await` 세 번 → 300 × 3 = **약 900ms** / `Promise.all` → **약 300ms**
- 주문 흐름은 Promise.all 불가 : 다음 단계가 **이전 단계 결과(orderId, payAmount)** 를 필요로 함
- 하나라도 reject 되면 전체가 catch 로 (R2 로 바꾸면 '화면 로딩 실패 : 영업 준비 중입니다 : 피자나라 역삼점')
- 🤔 실패한 주문도 주문번호 D-2003 소모 → 실제 서비스에선 빈 번호 · 데이터 낭비. 쿠폰 검사를 앞으로 옮기기는 async/await 쪽이 **줄 순서만 바꾸면 되어** 훨씬 쉬움

---

## 12. 오늘 배운 전체 흐름 한눈에 보기

> 이벤트(언제?) → 콜백(무엇을?) → 비동기 에러 우선 콜백 → promisify → async/await → Promise.all

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>오늘 흐름 한눈에 — 이벤트 콜백 + 비동기 콜백</title>
    <style> #chars.over { color: red; } </style>
</head>
<body>
    <!-- 브라우저가 이 태그들을 읽어 DOM "객체"로 만든다. id 는 객체를 구분하는 이름표 -->
    <textarea id="memo"></textarea>
    <div id="chars">0 / 100자</div>

    <form id="todo-form">
        <input type="text" id="todo-input">
        <button type="submit">추가</button>
    </form>
    <ul id="todo-list"></ul>
    <p id="todo-count">남은 할 일 : 0개</p>

    <button id="once-btn">한 번만</button>
    <button id="load-btn">가게 정보 불러오기</button>
    <p id="status"></p>

<script>
// script 를 body 맨 아래에 둔 이유 : 위의 요소(객체)가 다 만들어진 뒤에 실행해야 찾을 수 있다

// ─────────────────────────────────────────────────────────────
// [1] 이벤트 리스너 콜백 : 등록은 지금, 실행은 "이벤트가 일어날 때" 브라우저가
// ─────────────────────────────────────────────────────────────
const memo  = document.getElementById('memo');      // id 로 DOM 객체 꺼내기
const chars = document.getElementById('chars');

memo.addEventListener('input', e => {               // input : 글자가 바뀔 때마다 발생
    const len = e.target.value.length;              // e.target = 이벤트가 난 요소(memo)
    chars.textContent = len + ' / 100자';
    chars.classList.toggle('over', len > 100);      // 조건 true → class 추가 / false → 제거
});

// ─────────────────────────────────────────────────────────────
// [2] 반복되는 처리는 함수로 분리 → 추가/삭제 양쪽에서 재사용
// ─────────────────────────────────────────────────────────────
const todoList = document.getElementById('todo-list');
function updateCount() {
    const n = todoList.querySelectorAll('li').length;          // 현재 li 개수를 직접 셈
    document.getElementById('todo-count').textContent = '남은 할 일 : ' + n + '개';
}

// ─────────────────────────────────────────────────────────────
// [3] submit + preventDefault : form 기본 동작(새로고침)을 막고 JS 로 처리
// ─────────────────────────────────────────────────────────────
const todoInput = document.getElementById('todo-input');
document.getElementById('todo-form').addEventListener('submit', e => {
    e.preventDefault();                         // 새로고침 막기
    const text = todoInput.value.trim();        // 앞뒤 공백 제거
    if (text === '') return;                    // 빈 값이면 아무것도 안 함

    const li = document.createElement('li');    // 새 객체(요소) 만들기
    li.innerHTML = '<span></span> <button class="del">삭제</button>';  // 고정 구조 → innerHTML
    li.querySelector('span').textContent = text;                        // 사용자 입력 → textContent (안전)
    todoList.appendChild(li);                   // 화면(부모)에 붙이기

    todoInput.value = '';
    updateCount();
});

// ─────────────────────────────────────────────────────────────
// [4] 이벤트 위임 : 부모 하나에 리스너 1개. 버블링으로 자식 클릭이 부모까지 올라온다
//     → 나중에 추가된 li 의 삭제 버튼도 처리, 1,000개여도 리스너는 1개
// ─────────────────────────────────────────────────────────────
todoList.addEventListener('click', e => {
    if (e.target.classList.contains('del')) {   // 실제로 누른 게 삭제 버튼일 때만
        e.target.closest('li').remove();        // 가장 가까운 조상 li 를 삭제
        updateCount();
    }
});

// ─────────────────────────────────────────────────────────────
// [5] { once: true } + 이름 있는 콜백
//     handleOnce()  ← 괄호를 붙이면 지금 실행되고 undefined 가 등록되므로 ❌
// ─────────────────────────────────────────────────────────────
function handleOnce() { console.log('첫 클릭'); }
document.getElementById('once-btn').addEventListener('click', handleOnce, { once: true });

// ─────────────────────────────────────────────────────────────
// [6] 이벤트 루프 : 0ms 타이머도 "지금 코드가 다 끝난 뒤" 실행
//     콜 스택 → (setTimeout 은 Web API 에 맡기고 바로 끝) → 태스크 큐 → 스택이 비면 이벤트 루프가 꺼내 실행
// ─────────────────────────────────────────────────────────────
console.log('A');
setTimeout(() => console.log('B'), 0);
console.log('C');                               // 출력 : A → C → B

// ─────────────────────────────────────────────────────────────
// [7] 에러 우선 콜백 (err, data) : 비동기 함수는 return 으로 결과를 못 준다 → 콜백으로 전달
// ─────────────────────────────────────────────────────────────
const shops = { R1: { name: '김밥천국', open: true }, R2: { name: '피자나라', open: false } };

function getShop(id, callback) {
    setTimeout(() => {                                       // 서버 응답 지연 흉내 (300ms)
        const shop = shops[id];
        if (!shop) {                                         // ① "없음"을 먼저 검사해야
            callback(new Error('없는 가게 (id: ' + id + ')'));
            return;                                          //    실패 후 아래 코드 실행 막기
        }
        if (!shop.open) {                                    // ② shop.open 을 읽어도 TypeError 가 안 남
            callback(new Error('영업 준비 중 : ' + shop.name));
            return;
        }
        callback(null, shop);                                // 성공 : 첫 인자는 null
    }, 300);
}
function getMenu(id, callback) {
    setTimeout(() => callback(null, ['참치김밥', '라볶이']), 300);
}

// ─────────────────────────────────────────────────────────────
// [8] promisify : 콜백 함수 → Promise 를 돌려주는 함수 (함수를 받아 함수를 돌려주는 고차 함수)
//     err 가 있으면 reject, 없으면 resolve  → 콜백 지옥 탈출 준비
// ─────────────────────────────────────────────────────────────
function promisify(fn) {
    return (arg) => new Promise((resolve, reject) =>
        fn(arg, (err, data) => err ? reject(err) : resolve(data))
    );
}
const getShopP = promisify(getShop);
const getMenuP = promisify(getMenu);

// ─────────────────────────────────────────────────────────────
// [9] 이벤트 + async/await + try/catch + Promise.all : 오늘 배운 것 전부 조합
// ─────────────────────────────────────────────────────────────
document.getElementById('load-btn').addEventListener('click', async () => {
    const status = document.getElementById('status');
    status.textContent = '로딩 중...';          // 동기 코드라 클릭 즉시 표시

    try {
        const start = Date.now();
        // 가게 정보와 메뉴는 서로의 결과가 필요 없다 → 동시에 요청 (약 300ms, 따로 await 하면 600ms)
        // 배열에는 함수 자체가 아니라 "호출한 결과(Promise)"를 넣는다
        const [shop, menu] = await Promise.all([getShopP('R1'), getMenuP('R1')]);
        status.textContent = shop.name + ' / ' + menu.join(', ') + ' (' + (Date.now() - start) + 'ms)';
    } catch (err) {                               // 어느 요청이 실패해도 여기 한 곳에서 처리
        status.textContent = '실패 : ' + err.message;   // 'R2' 로 바꾸면 → 실패 : 영업 준비 중 : 피자나라
    }
});
// 참고 : 순서가 필요한 흐름(재고 → 결제 → 배송)은 Promise.all 이 아니라
//        const a = await 1단계(); const b = await 2단계(a); … 처럼 차례로 await
</script>
</body>
</html>
```
