# 261224 Node.js 비동기 처리 — 콜백 · Promise · 체이닝 · 에러 처리 · async/await 정리

> 흐름: 실행 순서(이벤트 루프) → 콜백 → 콜백 지옥 → Promise → then 체이닝 → 에러 처리 → async/await → 회원가입 파이프라인
> **한 줄 요약**: 비동기 결과를 받는 방법은 콜백 → Promise → async/await 순서로 발전했고, 뒤로 갈수록 읽기 쉽고 에러 처리가 한 곳에 모인다.

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| I/O 콜백 | 파일 읽기 · DB 조회 같은 작업이 **끝났을 때** 실행되는 콜백 |
| 콜백 함수 | 작업이 끝나면 불러 달라고 맡기는 함수 |
| 에러 우선 콜백 | 첫 번째 인자가 항상 에러인 Node.js의 약속 `(err, data)` |
| 콜백 지옥 | 콜백 안에 콜백이 계속 중첩되어 피라미드처럼 깊어진 코드 |
| 제어의 역전(IoC) | 실행 흐름의 제어권을 외부에 넘기는 것. 콜백에서는 내 함수를 언제 · 몇 번 부를지 상대가 정함 |
| Promise | 나중에 생길 결과를 담는 객체 |
| pending / fulfilled / rejected | 대기 / 이행(성공) / 거부(실패) |
| settled | 이행 또는 거부로 결정된 상태. 다시 바뀌지 않음 |
| executor | `new Promise(...)` 에 넘기는 함수. **즉시** 실행됨 |
| then 체이닝 | `then` 이 새 Promise를 돌려주므로 점(.)으로 이어 쓰는 것 |
| catch / finally | 실패 처리 / 성공 · 실패와 무관하게 실행 |
| async / await | Promise를 동기 코드처럼 읽고 쓰는 문법 |
| `Promise.allSettled` | 일부가 실패해도 모든 결과를 받는 메서드 |
| 지수 백오프 | 재시도할수록 더 오래 기다리는 방식 (50 → 100 → 200ms) |

---

## 1. 이벤트 루프 복습

```text
동기 코드 → process.nextTick → Promise(마이크로태스크) → 타이머 → I/O → setImmediate
```

- 비동기 콜백은 **지금 실행 중인 코드가 모두 끝난 뒤** 실행된다.
- I/O 콜백 안에서는 `setImmediate` 가 `setTimeout(…, 0)` 보다 먼저다.
- ⚠️ `.mjs` 파일의 **최상위**에서는 Promise가 nextTick보다 먼저 나온다.

---

## 2. 콜백 함수

### 2-1. 왜 return이 아니라 콜백으로 받을까?

1. JS는 싱글 스레드라서 오래 걸리는 작업을 동기로 처리하면 전체가 멈춘다(블로킹). 그래서 작업을 **맡기기만 하고** 다음 줄로 간다.
2. 결과는 함수가 **이미 끝난 뒤**에 생기므로 `return` 으로 줄 수 없다. 그래서 결과를 받을 함수를 미리 넘긴다.

### 2-2. 에러 우선 콜백

| 상황 | 호출 방법 |
|---|---|
| 실패 | `callback(new Error('이유'))` |
| 성공 | `callback(null, 결과)` |

```js
function saveDB(user, callback) {
  setTimeout(() => {
    if (!user.email.includes('@')) {
      return callback(new Error('이메일 형식 오류'));   // 실패 : 첫 번째 인자에 Error
    }
    callback(null, { ...user, id: 101 });              // 성공 : 첫 번째 인자는 null
  }, 200);
}

saveDB({ name: 'andy', email: 'andy@test.com' }, (err, saved) => {
  if (err) return console.log('실패 : ' + err.message);   // 에러부터 확인하고 return
  console.log('저장 : ' + saved.id);
});
```

> ⚠️ `return` 을 빠뜨리면 아래 성공 코드까지 실행되어 콜백이 두 번 불릴 수 있다.

### 2-3. 콜백 지옥

```js
saveDB(user, (err, saved) => {
  if (err) return done(err);
  sendEmail(saved, (err, mailed) => {
    if (err) return done(err);
    getResult(mailed, (err, result) => {
      if (err) return done(err);
      done(null, result);
    });
  });
});
```

| 문제 | 내용 |
|---|---|
| 가독성 | 단계가 늘수록 오른쪽으로 깊어진다 |
| 에러 처리 | 단계마다 `if (err)` 를 반복한다 |
| 제어의 역전 | 내 콜백을 언제 · 몇 번 부를지 상대 함수에 맡긴다 |
| 순서 변경 | 단계를 추가하거나 바꾸려면 중첩 구조를 고쳐야 한다 |

---

## 3. Promise 기초

함수가 결과 대신 **Promise를 바로 돌려주고**, 받은 쪽이 `then` 으로 다음 할 일을 붙인다. 그래서 콜백과 달리 **제어권이 호출한 쪽에 남는다**.

```text
                ┌─ resolve(값)  → 이행(fulfilled) → then 이 값을 받음
대기(pending) ──┤
                └─ reject(에러) → 거부(rejected)  → catch 가 에러를 받음
                   (throw 포함)
```

```js
function myWork(work) {
  return new Promise((resolve, reject) => {        // executor : 즉시 실행
    if (work === 'done') resolve('게임 가능');
    else reject(new Error('게임 불가능'));
  });
}

myWork('done').then(v => console.log(v));                    // 게임 가능
myWork('doing').catch(err => console.log(err.message));      // 게임 불가능
```

- **executor는 즉시**, `then` · `catch` 콜백은 **나중에**(마이크로태스크 큐) 실행된다.
- `resolve` 를 두 번 불러도 **첫 번째 결정만** 유지된다.
- `resolve` 도 `reject` 도 부르지 않으면 계속 pending이라 `then` 콜백은 실행되지 않는다.

자주 쓰는 도우미 함수:

```js
const delay = (ms, value) =>
  new Promise(resolve => setTimeout(() => resolve(value), ms));   // ms 뒤에 value 로 이행
```

---

## 4. then 체이닝

### 4-1. 값 전달 규칙

| then 콜백이 하는 일 | 다음 then이 받는 값 |
|---|---|
| 일반 값을 return | 그 값 |
| Promise를 return | 끝날 때까지 **기다린 뒤** 그 결과 |
| return 없음 | `undefined` |
| throw 또는 거부된 Promise | then을 건너뛰고 가장 가까운 catch로 |

```js
Promise.resolve(40000)
  .then(price => price * 0.9)                 // 일반 값 → 36000
  .then(price => delay(100, price + 3000))    // Promise → 100ms 기다린 뒤 39000
  .then(price => console.log(price))          // 39000 출력, return 없음
  .then(v => console.log(v));                 // undefined
```

### 4-2. 실무 연습: 주문 처리

```js
const checkStock = order => delay(100).then(() => {
  const total = priceTable[order.item] * order.count;
  return { ...order, total };                 // 원본은 그대로, total 을 추가한 새 객체
});

// 콜백 지옥이 한 줄 흐름으로 바뀐다
const processOrder = order => checkStock(order).then(pay).then(requestDelivery);
```

### 4-3. ⚠️ then에는 "함수"를 넘긴다

| 코드 | 결과 |
|---|---|
| `.then(calcPrice)` | ✅ 차례가 되면 실행 |
| `.then(() => sendReceipt(order))` | ✅ 인자가 필요하면 화살표 함수로 감싼다 |
| `.then(sendReceipt(order))` | ❌ 체인을 만드는 순간 **바로 실행** |
| `.then(console.log('체인 끝'))` | ❌ '체인 끝'이 거의 맨 처음에 출력 |

> 실무에서 위험한 이유: 결제가 실패해도 영수증이 먼저 발송된다.

**🤔 생각해 보기**: `checkStock` 에서 `return { ...order, total }` 을 빠뜨리면?

<details>
<summary>답 보기</summary>

`pay` 가 `undefined` 를 받는다. `order.total` 을 읽는 순간 TypeError가 나고 체인이 거부된다.

</details>

---

## 5. Promise 에러 처리

```js
registerByPromise(user)
  .then(result => console.log(result))        // 앞에서 실패하면 건너뜀
  .catch(err => console.log(err.message))     // 어느 단계의 실패든 여기로
  .finally(() => console.log('완료'));        // 항상 실행 (로딩 종료, 자원 정리)
```

| catch 안에서 | 결과 |
|---|---|
| `return 0` | 대체값으로 **회복**, 다음 then으로 진행 |
| `return new Error(…)` | ❌ Error가 **성공 값**이 되어 오류가 사라짐 |
| `throw err` | ✅ 다시 던져서 호출한 쪽에 알림 |
| `throw new Error('가입 실패', { cause: err })` | ✅ 원래 원인을 보존하며 던짐 |

- `then(성공, 실패)` 의 실패 콜백은 **같은 then의 성공 콜백**에서 난 오류를 못 잡는다. 체인 끝의 `catch` 가 안전하다.
- catch 없는 거부가 있으면 Node.js는 오류를 출력하고 **프로세스를 종료**한다.

---

## 6. async / await

| 규칙 | 설명 |
|---|---|
| `async` 함수 | 항상 Promise를 반환. return → 이행, throw → 거부 |
| `await` | Promise가 끝날 때까지 **그 함수만** 멈춤. 프로그램 전체는 멈추지 않음 |
| 오류 처리 | `try / catch / finally` |
| 쓸 수 있는 곳 | async 함수 안, 또는 `.mjs` 파일 최상위 |

```js
async function tryWork() {
  try {
    const v = await myWork('doing');          // 거부되면 여기서 throw 된 것처럼 동작
    console.log(v);
  } catch (err) {
    console.log('catch : ' + err.message);
  } finally {
    console.log('finally : 정리 완료');
  }
}
```

**⚠️ forEach 안의 await는 기다려 주지 않는다**

```js
fruits.forEach(async f => console.log(await fetchFruit(f)));   // ❌ 다음 줄이 먼저 실행됨
for (const f of fruits) console.log(await fetchFruit(f));      // ✅ 하나씩 차례로
```

### 세 방식 비교

| | 콜백 | Promise | async / await |
|---|---|---|---|
| 결과 받기 | 콜백의 매개변수 | `then` | `const v = await …` |
| 에러 처리 | 단계마다 `if (err)` | `catch` 한 곳 | `try / catch` |
| 순서 연결 | 중첩 | 체이닝 | 위에서 아래로 |

---

## 7. 종합: 회원가입 파이프라인

```text
validate(입력 검사) → saveDB → [메일(재시도) + 쿠폰] 동시에 → 결과 보고
```

| 단계 | 실패하면 | 방법 |
|---|---|---|
| 입력 검사 · DB 저장 | 가입 자체가 실패 | `try / catch` |
| 메일 · 쿠폰 | 가입은 유지, 결과만 '실패' | `Promise.allSettled` |
| 일시적인 메일 서버 오류 | 다시 시도 | `retry` + 지수 백오프 |

```js
async function retry(task, { retries = 3, wait = 50 } = {}) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await task();                        // await 가 있어야 여기 catch 가 잡는다
    } catch (err) {
      if (attempt >= retries) throw err;          // 마지막까지 실패 → 호출한 쪽으로
      await delay(wait * 2 ** (attempt - 1));     // 50 → 100 → 200 …
    }
  }
}
```

> `retry` 에는 Promise가 아니라 **함수** `() => sendEmail(user)` 를 넘긴다. Promise는 이미 시작된 작업이라 다시 실행할 수 없다.

---

## 8. 작업 전 버전 확인

작업할 때는 **버전을 먼저 확인**하고, 그 버전에서 쓸 수 있는 문법과 함수인지 본다.

```bash
node -v      # 이번 실습은 22 이상
```

| 기능 | 필요한 환경 |
|---|---|
| 내장 `fetch` | Node.js 18+ |
| `Promise.withResolvers()` | Node.js 22+ |
| `import`, 최상위 `await` | ES 모듈 (`.mjs`) |
| `require` | CommonJS (`.cjs`). `.mjs` 에서는 오류 |

---

## 9. 오늘 배운 전체 흐름 한눈에 보기

`flow.mjs` 로 저장하고 `node flow.mjs` 로 실행한다.

```js
// ms 뒤에 value 로 이행되는 Promise (서버 응답이 걸리는 시간을 흉내)
const delay = (ms, value) => new Promise(resolve => setTimeout(() => resolve(value), ms));

// [1] 실행 순서 : 동기 → Promise → 타이머
console.log('1. 동기 시작');
setTimeout(() => console.log('4. 타이머'), 0);                 // 0이어도 맨 나중
Promise.resolve().then(() => console.log('3. Promise.then'));  // 마이크로태스크
console.log('2. 동기 끝');
await delay(50);                                               // 위 출력이 끝날 때까지 대기

// [2] 에러 우선 콜백 : 결과를 return 이 아니라 callback(err, data) 로 전달
const prices = { 키보드: 40000 };
function findPrice(item, callback) {
  setTimeout(() => {
    if (!(item in prices)) return callback(new Error('없는 상품 : ' + item));  // 실패
    callback(null, prices[item]);                                              // 성공
  }, 50);
}
findPrice('키보드', (err, price) => {
  if (err) return console.log(err.message);                    // 항상 에러부터 확인
  console.log('[콜백] 가격 : ' + price);
});
await delay(100);

// [3] 콜백 함수를 Promise 로 감싸기 : err → reject, data → resolve
const findPriceP = item => new Promise((resolve, reject) =>
  findPrice(item, (err, price) => (err ? reject(err) : resolve(price))));

// [4] 단계별 함수 : 모두 Promise 를 return 하고, 받은 객체에 값을 더해 다음으로 넘긴다
const checkStock = order => findPriceP(order.item)
  .then(price => ({ ...order, total: price * order.count }));
const pay = order => delay(50, { ...order, payId: 'P-5001' });
const deliver = order => delay(50, `${order.user}님 주문 완료 (${order.total}원, ${order.payId})`);

const order = { user: 'andy', item: '키보드', count: 2 };
const wrongOrder = { ...order, item: '모니터' };               // 가격표에 없는 상품

// [5] then 체이닝 : 콜백 지옥 없이 순서대로. then 에는 함수를 넘긴다 (괄호 X)
const pending = checkStock(order).then(pay).then(deliver);
console.log('[체이닝] 호출 직후 :', pending);                  // Promise { <pending> }
await pending.then(msg => console.log('[체이닝] ' + msg));

// [6] 에러 처리 : checkStock 에서 실패 → pay, deliver 를 건너뛰고 catch 로
await checkStock(wrongOrder).then(pay).then(deliver)
  .catch(err => console.log('[catch] ' + err.message))
  .finally(() => console.log('[finally] 성공 · 실패와 무관하게 실행'));

// [7] async / await : [5], [6] 과 같은 일을 위에서 아래로 읽히게
async function processOrder(order) {
  try {
    const stocked = await checkStock(order);                   // 끝날 때까지 이 함수만 멈춤
    const paid = await pay(stocked);                           // 앞 결과를 다음 단계로
    return await deliver(paid);                                // await 해야 여기서 오류를 잡음
  } catch (err) {
    return '주문 실패 : ' + err.message;                       // 모든 단계의 오류를 한 곳에서
  }
}

// [8] 여러 건은 for…of 로 차례대로 (forEach 는 await 를 기다려 주지 않는다)
for (const o of [order, wrongOrder]) {
  console.log('[async] ' + await processOrder(o));
}

// [9] 재시도 : 가끔 실패하는 작업을 다시 시도. "함수"를 받아야 다시 실행할 수 있다
async function retry(task, retries = 3) {
  for (let n = 1; ; n++) {
    try { return await task(); }
    catch (err) {
      if (n >= retries) throw err;                             // 끝까지 실패하면 던지기
      console.log(`[재시도] ${n}회 실패 : ${err.message}`);
      await delay(50 * 2 ** (n - 1));                          // 50 → 100ms 점점 길게
    }
  }
}
let failLeft = 1;                                              // 메일은 처음 1번만 실패
const sendMail = async () => {
  if (failLeft-- > 0) throw new Error('메일 서버 응답 없음');
  return '발송';
};
const giveCoupon = async () => { throw new Error('쿠폰 재고 없음'); };

// [10] allSettled : 서로 독립인 작업을 동시에 실행하고, 일부가 실패해도 결과를 모두 받는다
const [mail, coupon] = await Promise.allSettled([retry(sendMail), giveCoupon()]);
console.log('[마무리] 메일 :', mail.status, '/ 쿠폰 :', coupon.status);
```

실행 결과:

```text
1. 동기 시작
2. 동기 끝
3. Promise.then
4. 타이머
[콜백] 가격 : 40000
[체이닝] 호출 직후 : Promise { <pending> }
[체이닝] andy님 주문 완료 (80000원, P-5001)
[catch] 없는 상품 : 모니터
[finally] 성공 · 실패와 무관하게 실행
[async] andy님 주문 완료 (80000원, P-5001)
[async] 주문 실패 : 없는 상품 : 모니터
[재시도] 1회 실패 : 메일 서버 응답 없음
[마무리] 메일 : fulfilled / 쿠폰 : rejected
```
