# 261221 자바스크립트 객체(Object) — 참조와 복사 · 구조 분해 · 객체 배열 CRUD · JSON · class · 상속 · 종합 프로젝트 정리

> 진행 범위: 실습 **04 ~ 10** (핵심 원리 → 실무 데이터 → class → 종합 프로젝트)
> 04 참조와 복사 → 05 구조 분해 · 전개 · 단축 속성 → 06 객체 배열 CRUD → 07 JSON과 API 데이터 변환
> → 08 생성자 함수와 class → 09 class 상속 · #private · 다형성 → 10 도서 대출 관리 → (참고) React와 불변 업데이트

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| 원시값 | 숫자·문자열·불리언·undefined·null(+symbol, bigint). **값 자체가 복사**되고 바꿀 수 없음(불변) |
| 참조(주소) | 객체는 변수에 **메모리 주소**만 들어 있음 → 대입하면 주소가 복사됨 |
| 스택 / 힙 | 스택: 변수 이름 + 주소(빠름) / 힙: 실제 객체 데이터 |
| 참조 할당 `b = a` | 새 객체 X. 두 변수가 **같은 객체**를 가리킴 |
| 객체 `===` | 내용이 아니라 **같은 객체(같은 주소)인지** 비교 |
| 얕은 복사 `{...obj}` | 겉 한 겹만 새로 만듦. 안쪽 중첩 객체는 주소 공유 |
| 깊은 복사 `structuredClone` | 안쪽까지 전부 새로 만듦. 원본과 완전히 독립 |
| `const` | **재할당만** 막음. 객체 내부 속성 수정은 가능 |
| `Object.freeze` | 속성 수정·추가·삭제 막음 (단, **얕은 동결**) |
| 콘솔 지연 평가 | `console.log(obj)`는 주소를 기억 → 펼치는 순간의 최신 값을 보여줌 |
| 구조 분해 할당 | 객체는 **키 이름**, 배열은 **순서**로 값을 꺼내 변수에 담음 |
| `{ total: amount }` / `{ coupon = '없음' }` | 이름 바꾸기(`:`) / 기본값(`=`, **undefined일 때만** 적용) |
| rest `...` | 구조 분해에서 "나머지"를 새 배열/객체로 묶음 |
| 옵션 객체 패턴 | 함수 매개변수를 `{ a = 1, b = 2 } = {}`로 받기 |
| 전개 연산자 병합 | `{ ...defaults, ...userOptions }` → **뒤에 오는 값이 이김** |
| 단축 속성 / 계산된 속성 | `{ age }` = `{ age: age }` / `{ ['is' + 'Adult']: true }` |
| 객체 배열 CRUD | 추가 `[...arr, x]` · 조회 `find/filter` · 수정 `map + {...}` · 삭제 `filter` |
| 불변 업데이트 | 원본을 고치지 않고 **새 배열·새 객체**를 만들어 교체 |
| `JSON.parse` / `JSON.stringify` | 문자열 → 객체 / 객체 → 문자열 |
| JSON 복사의 한계 | Date → 문자열, undefined·함수·symbol 속성은 **사라짐** |
| `reduce`로 그룹 집계 | `acc[key] = (acc[key] \|\| 0) + 값` |
| 생성자 함수 + `new` | 같은 모양의 객체를 찍어 내는 함수. `new`가 빈 객체를 만들어 `this`로 연결 |
| `prototype` | 모든 인스턴스가 **공유**하는 메서드 보관소 (인스턴스마다 복사 X) |
| `class` | 생성자 함수 + prototype을 읽기 쉽게 쓴 문법 (`typeof` 는 `'function'`) |
| `constructor` | `new` 할 때 자동 실행되는 초기화 함수 |
| `get` / `set` | 속성처럼 읽고 쓰지만 실제로는 함수 실행 (계산값 · 유효성 검사) |
| `static` | 인스턴스가 아니라 **클래스 자체**에 붙는 메서드 (`Member.compare`) |
| `instanceof` | 이 객체가 그 클래스(또는 부모 클래스)로 만들어졌는지 |
| `extends` / `super` | 부모 클래스 상속 / 부모의 constructor · 메서드 호출 |
| 오버라이딩 | 부모 메서드를 자식에서 같은 이름으로 다시 정의 |
| `#private` | 클래스 밖에서 읽기·쓰기 불가 → 메서드로만 변경 (캡슐화) |
| 다형성 | 다른 클래스 객체를 **같은 메서드 이름**으로 다루면 각자 맞게 동작 |
| `throw` / `try...catch` | 잘못된 요청을 에러로 알리고, 호출하는 쪽에서 처리 |
| `localStorage` | 브라우저에 **문자열**로 영구 저장 → `JSON.stringify` / `parse` 필요 |
| 인스턴스 복원 | JSON에서 꺼낸 일반 객체를 `new Book(data)`로 다시 class 인스턴스로 |
| 단방향 렌더링 | 데이터를 바꾸고 → `render()`가 화면을 통째로 다시 그림 |
| 이벤트 위임 + `data-*` | 부모 하나에 리스너, `closest` · `dataset`으로 어떤 버튼인지 판별 |
| `escapeHtml` | 사용자 입력을 `innerHTML`에 넣기 전 `<` `>` 등을 바꿔 XSS 방지 |
| React | 컴포넌트 · state · 가상 DOM. **주소 비교**로 변경 감지 → 불변 업데이트 필수 |

---

## 1. 참조와 복사 (04)

### 1-1. 원시값 vs 객체

```js
// 원시값 : 값 자체가 복사된다
let a = 10;
let b = a;
b = 20;
console.log(a, b);          // 10 20  ← a는 그대로

// 객체 : 주소가 복사된다 (참조 할당)
const p1 = { name: '마우스', price: 29000 };
const p2 = p1;              // 새 객체 X, 같은 주소
p2.price = 0;
console.log(p1.price);      // 0      ← p1도 바뀜
console.log(p1 === p2);     // true   ← 같은 객체
```

```
스택                         힙
p1 ─┐
    ├──▶ 0x01 ─────────▶ { name: '마우스', price: 0 }
p2 ─┘
```

### 1-2. 내용이 같아도 다른 객체

```js
console.log({ x: 1 } === { x: 1 });   // false ← {}를 쓸 때마다 새 객체(새 주소)
const p3 = { x: 1 }, p4 = { x: 1 };
console.log(p3.x === p4.x);           // true  ← 안의 원시값끼리는 값 비교
```

### 1-3. 참조 할당 · 얕은 복사 · 깊은 복사

| 구분 | 코드 | 새 객체? | 중첩 객체 |
|---|---|---|---|
| 참조 할당 | `const b = a` | ❌ | 공유 |
| 얕은 복사 | `{ ...a }`, `Object.assign({}, a)` | 겉만 ⭕ | **공유** |
| 깊은 복사 | `structuredClone(a)` | 전부 ⭕ | 독립 |

```js
const user = { name: '김민준', address: { city: '서울' } };

// 얕은 복사
const copy = { ...user };
copy.name = '이서연';          // 겉 속성 → 원본 영향 X
copy.address.city = '부산';    // 중첩 객체 → 주소 공유 → 원본도 바뀜!
// user.name = 김민준 / user.address.city = 부산

// 깊은 복사
const deep = structuredClone(user);
deep.address.city = '대구';
// user.address.city = 부산 / deep.address.city = 대구
```

> 💡 **콘솔에서 바뀐 값이 미리 보이는 이유** — `console.log(copy)` 다음 줄에서 값을 바꿨는데, ▶를 펼치면 바뀐 값이 보인다.
> 콘솔은 객체를 바로 찍지 않고 **주소만 기억**했다가(지연 평가), 펼치는 순간 그 주소의 최신 값을 읽기 때문.
> 그 시점의 값을 보고 싶으면 `console.log(JSON.stringify(copy))`로 찍는다.

### 1-4. `const`와 `Object.freeze`

```js
const settings = { volume: 5 };
settings.volume = 8;            // ✅ 가능 — 주소는 그대로, 힙 안의 내용만 수정
// settings = { volume: 8 };    // ❌ TypeError — 스택의 주소를 바꾸려는 재할당

const config = Object.freeze({ theme: 'dark' });
config.theme = 'light';         // 조용히 무시됨 (strict 모드면 에러)
console.log(config.theme, Object.isFrozen(config));   // dark true
```

| | 막는 것 |
|---|---|
| `const` | 변수에 **다른 객체를 다시 넣는 것** (재할당) |
| `Object.freeze()` | 객체 **안의 속성**을 바꾸는 것 (단, 중첩 객체 안쪽은 못 막음 = 얕은 동결) |

> const가 내부까지 잠그지 않는 이유: 매번 `push`나 상태 갱신마다 전체를 새로 만들어야 하는 비효율을 피하기 위해.
> → "가리키는 대상(정체성)은 고정, 내부 상태는 자유롭게"

### 💡 생각해 보기

1. **함수에 객체를 넘겨 안에서 속성을 바꾸면 밖의 객체도 바뀐다.** 인자로 객체 자체가 아니라 **주소**가 전달되기 때문.
2. **불변 업데이트가 권장되는 이유**
   - React·Vue는 이전/현재 상태의 **주소만 비교**해서 다시 그릴지 결정 → 원본을 직접 고치면 주소가 같아 변경을 모름
   - 원본이 훼손되지 않아 사이드 이펙트 방지, 이전 상태 추적(디버깅)이 쉬움

---

## 2. 구조 분해 할당 · 전개 연산자 · 단축 속성 (05)

```js
const order = {
    id: 'A-101',
    customer: { name: '박도윤', grade: 'VIP' },
    items: ['키보드', '마우스', '패드'],
    total: 118000
};
```

### 2-1. 객체 구조 분해 — **이름**이 같아야 한다

```js
const { id, total } = order;                      // 'A-101', 118000
const { total: amount, coupon = '없음' } = order; // 이름 바꾸기 + 기본값
const { customer: { name, grade } } = order;      // 중첩 구조 분해 → '박도윤', 'VIP'
```

- `:` 왼쪽 = 원래 키, 오른쪽 = 새 변수 이름
- `=` 기본값은 값이 **undefined일 때만** 적용 → `coupon: null`이면 결과는 `null` (생각해 보기 1)
- 중첩 구조 분해에서 상위 경로(`customer`)가 undefined/null이면 TypeError

### 2-2. 배열 구조 분해 — **순서**로 꺼낸다 / rest

```js
const [first, ...others] = order.items;    // '키보드', ['마우스', '패드']
const [, second] = order.items;            // 쉼표로 건너뛰기 → '마우스'

const { items, ...summary } = order;       // 객체 rest : items 빼고 나머지
Object.keys(summary);                      // ['id', 'customer', 'total']
```

### 2-3. 옵션 객체 패턴 (매개변수 구조 분해)

```js
function createButton({ text = '확인', color = 'blue', size = 'md' } = {}) {
    return '[' + size + '] ' + text + ' (' + color + ')';
}
createButton({ text: '저장', color: 'green' });   // [md] 저장 (green)
createButton();                                   // [md] 확인 (blue)
```

- 끝의 `= {}`가 없으면 인자 없이 호출할 때 `undefined`를 구조 분해하려다 에러
- 순서 상관없이 필요한 옵션만 이름으로 넘길 수 있다

### 2-4. 설정 병합 — 뒤에 오는 값이 이긴다

```js
const defaults    = { theme: 'light', fontSize: 14, autosave: true };
const userOptions = { fontSize: 18 };

{ ...defaults, ...userOptions }   // {theme:'light', fontSize:18, autosave:true}  ✅
{ ...userOptions, ...defaults }   // fontSize:14 ← 기본값이 사용자 설정을 덮어씀 ❌
```

| 병합 방식 | 도구 | 특징 |
|---|---|---|
| 얕은 병합 | `...`, `Object.assign` | 중첩 객체는 통째로 교체 |
| 깊은 병합 | 재귀 함수, Lodash `merge` | 안쪽 세부 속성까지 합침 |
| 널 병합 기반 | `??` | null/undefined가 기본값을 지우지 않게 |

> 이점: 사용자는 바꾸고 싶은 것만 넘기면 되고, `defaults` 원본은 그대로(매번 새 객체) → 설정 간섭 차단

### 2-5. 단축 속성 · 계산된 속성 이름

```js
const memberName = '최하은';
const age = 24;
const member = { name: memberName, age, ['is' + 'Adult']: age >= 19 };
// {"name":"최하은","age":24,"isAdult":true}
```

---

## 3. 객체 배열 CRUD — 회원 관리 (06)

```js
let nextId = 4;
let members = [
    { id: 1, name: '김민준', email: 'minjun@test.com',  active: true },
    { id: 2, name: '이서연', email: 'seoyeon@test.com', active: true },
    { id: 3, name: '박도윤', email: 'doyun@test.com',   active: false }
];
```

| 작업 | 변경(Mutation) 방식 ❌ | 불변 방식 ✅ |
|---|---|---|
| Create | `arr.push(x)` | `[...arr, x]` |
| Read | — | 여러 개 `filter`, 하나 `find` |
| Update | `arr[i].name = ...` | `arr.map(m => m.id === id ? { ...m, ...changes } : m)` |
| Delete | `arr.splice(i, 1)` | `arr.filter(m => m.id !== id)` |

```js
function addMember(name, email) {
    if (members.some(m => m.email === email)) {          // 중복 검사
        console.log(`추가 실패 : 이미 등록된 이메일 (${email})`);
        return null;
    }
    const member = { id: nextId++, name, email, active: true };   // id 자동 증가 + 단축 속성
    members = [...members, member];
    return member;
}

const findMember   = id => members.find(m => m.id === id) ?? null;

function updateMember(id, changes) {
    members = members.map(m => (m.id === id ? { ...m, ...changes } : m));
    return findMember(id);
}

function deleteMember(id) {
    const before = members.length;
    members = members.filter(m => m.id !== id);
    return members.length !== before;                    // 실제로 줄었으면 true
}
```

### 불변 업데이트 확인

```js
const before = members;                                  // 수정 전 배열의 주소를 잡아 둠
updateMember(3, { name: '박도윤(복귀)', active: true });
before.find(m => m.id === 3).name;                       // '박도윤' ← 옛 배열은 그대로
```

- `map`이 **새 배열**을 만들어 `members`에 넣었기 때문에 `before`는 여전히 옛 배열을 가리킨다
- 모든 연산이 새 배열을 반환 → `filter().map().sort()` 같은 **메서드 체이닝**이 쉬움

### 💡 생각해 보기

1. **삭제 후 추가하면 id는 5** — 그게 안전하다. 탈퇴한 2번의 주문·게시글·로그가 남아 있는데 id를 재사용하면 데이터가 섞인다.
2. **10만 명에서 `find`** — 처음부터 끝까지 훑는 선형 탐색(O(n)). `Map`이나 `{ [id]: member }` 구조로 바꾸면 id로 바로 찾음(O(1)).

---

## 4. JSON과 API 응답 데이터 변환 (07)

### 4-1. parse / stringify 흐름

```
서버 ──(JSON 문자열)──▶ JSON.parse ──▶ JS 객체로 가공 ──▶ JSON.stringify ──(문자열)──▶ 서버
```

```js
const res = JSON.parse(responseText);   // 문자열 → 객체
const orders = res.data.orders;
console.log('응답 상태 : ' + res.status + ' · 주문 ' + orders.length + '건');
```

### 4-2. 없을 수도 있는 값 — `?.` + `??`

```js
const cityOf = o => o.user.address?.city ?? '주소 미등록';
orders.forEach(o => console.log(o.id + '번 ' + o.user.name + ' · ' + cityOf(o)));
// 2번 이영희 · 주소 미등록
```

### 4-3. 화면용 데이터로 변환 (map + reduce)

```js
const rows = orders.map(o => {
    const 금액 = o.items.reduce((s, it) => s + it.price * it.qty, 0);
    const 할인 = Math.round(금액 * (o.coupon?.rate ?? 0));   // coupon이 null이거나 아예 없어도 0
    const 수량 = o.items.reduce((s, it) => s + it.qty, 0);
    return { 주문번호: o.id, 고객: o.user.name, 상품수: 수량 + '개', 금액, 할인, 결제: 금액 - 할인 };
});
console.table(rows);
```

### 4-4. 그룹별 집계 (reduce → 객체)

```js
const byCity = orders.reduce((acc, o, i) => {
    const city = cityOf(o);
    acc[city] = (acc[city] || 0) + rows[i].결제;   // 처음 나온 키면 0에서 시작
    return acc;
}, {});
// {"서울":117000,"주소 미등록":197100,"부산":15000}
```

### 4-5. JSON 복사의 한계

```js
const withDate = { at: new Date('2026-12-15T00:00:00Z'), memo: undefined };

const copied = JSON.parse(JSON.stringify(withDate));
typeof copied.at;      // 'string'  ← Date가 ISO 문자열로 바뀌고 되돌아오지 않음
'memo' in copied;      // false     ← undefined 속성은 통째로 빠짐

const cloned = structuredClone(withDate);
typeof cloned.at;      // 'object'  ← Date 유지
'memo' in cloned;      // true
```

| 값 | `JSON.stringify` 결과 |
|---|---|
| Date | ISO 8601 문자열 (parse해도 문자열 그대로) |
| undefined · 함수 · symbol (속성 값) | 키-값 쌍이 **사라짐** |

> 한계를 알아야 하는 이유: **데이터 무결성** — 모르고 쓰면 날짜 계산이 깨지거나 속성이 조용히 사라진다.

### 💡 생각해 보기

1. **잘린 문자열 `'{"status":"ok"'`** → `JSON.parse`가 `SyntaxError`를 던지고 멈춤 → `try { ... } catch { ... }`로 대비
2. **orders를 그대로 화면에 그리면** → 그릴 때마다 계산과 `?.`/`??`가 반복되고, 서버 구조가 바뀌면 화면 코드 전체를 고쳐야 함 → 화면용 데이터(rows)를 한 번 만들어 두는 게 유지보수에 유리

---

## 5. 생성자 함수와 class (08)

### 5-1. 생성자 함수 + prototype

```js
const won = n => n.toLocaleString('ko-KR') + '원';

function Product(name, price) {      // 생성자 함수는 대문자로 시작하는 관례
    this.name = name;                // new 가 만든 빈 객체 = this
    this.price = price;
}
Product.prototype.label = function () {   // 공통 메서드는 prototype 에 한 번만
    return this.name + ' ' + won(this.price);
};

const p = new Product('마우스', 29000);
p.label();          // '마우스 29,000원'
Object.keys(p);     // ['name', 'price'] ← label 은 p 자신이 아니라 prototype 에 있음
```

```
p { name, price } ──(찾는 메서드가 없으면)──▶ Product.prototype { label }
```

- `new` 없이 `Product('키보드', 59000)` 호출 → `return`이 없으니 `x`는 **undefined**, `this`는 **window** → `window.name`, `window.price`가 생겨 전역이 오염됨 (strict 모드면 TypeError)

### 5-2. class — constructor · 메서드 · getter · setter · static

```js
class Member {
    constructor(name, email, point = 0) {
        this.name = name;
        this.email = email;          // ← 아래 set email() 을 거친다
        this.point = point;
    }

    addPoint(n) {                    // 메서드는 자동으로 prototype 에 들어감
        this.point += n;
        return this;                 // 체이닝
    }

    get grade() {                    // 괄호 없이 m.grade 로 읽음
        if (this.point >= 1000) return 'GOLD';
        if (this.point >= 500) return 'SILVER';
        return 'BASIC';
    }

    set email(value) {               // m.email = 값 할 때 실행 → 유효성 검사
        if (!value.includes('@')) {
            console.log('잘못된 이메일 : ' + value);
            return;                  // 저장하지 않고 무시
        }
        this._email = value;         // 실제 값은 _email 에 (같은 이름에 넣으면 setter 무한 호출)
    }

    get email() { return this._email; }

    static compare(a, b) {           // Member.compare 로 호출 (인스턴스 X)
        return b.point - a.point;    // 포인트 내림차순
    }
}

const m1 = new Member('김민준', 'minjun@test.com');
m1.addPoint(300).addPoint(400);
console.log(m1.name + ' : ' + m1.point + '점 · ' + m1.grade);   // 김민준 : 700점 · SILVER

m1.email = 'wrong-email';            // 잘못된 이메일 : wrong-email
console.log('이메일 유지 : ' + m1.email);                       // minjun@test.com

const m2 = new Member('이서연', 'seoyeon@test.com', 1200);
const m3 = new Member('박도윤', 'doyun@test.com', 100);
[m1, m2, m3].sort(Member.compare).map(m => m.name + '(' + m.grade + ')').join(' > ');
// 이서연(GOLD) > 김민준(SILVER) > 박도윤(BASIC)

m1 instanceof Member;   // true
typeof Member;          // 'function' ← class 도 결국 함수
```

> 💡 **grade 를 getter 로 만든 이유** — `this.grade = 'BASIC'`로 저장하면 포인트가 바뀔 때마다 grade 도 직접 고쳐야 하고, 깜빡하면 값이 어긋난다. getter 는 읽을 때마다 point 로 **계산**하니 항상 맞다.

---

## 6. class 상속 · #private · 다형성 (09)

### 6-1. 부모 클래스 — #private 재고

```js
class Product {
    #stock;                                  // private 필드 : 클래스 안에서만 접근

    constructor(name, price, stock) {
        this.name = name;
        this.price = price;
        this.#stock = stock;
    }

    get stock() { return this.#stock; }      // getter 만 있음 → 밖에서는 읽기 전용

    finalPrice() { return this.price; }

    describe() {                             // this.finalPrice() → 자식이 바꾸면 자식 것이 실행됨
        return '[일반] ' + this.name + ' ' + won(this.finalPrice());
    }

    sell(qty) {
        if (qty > this.#stock) {
            throw new Error(`${this.name} 재고 부족 (요청 ${qty} / 재고 ${this.#stock})`);
        }
        this.#stock -= qty;
        return this.finalPrice() * qty;
    }
}
```

### 6-2. 자식 클래스 — extends · super · 오버라이딩

```js
class DigitalProduct extends Product {
    constructor(name, price, fileSizeMB) {
        super(name, price, Infinity);        // 부모 constructor 먼저 호출 (this 쓰기 전에 필수)
        this.fileSizeMB = fileSizeMB;
    }
    describe() {                             // 오버라이딩 : 통째로 새로 정의
        return '[디지털] ' + this.name + ' ' + won(this.finalPrice()) + ' · ' + this.fileSizeMB + 'MB';
    }
}

class SaleProduct extends Product {
    constructor(name, price, stock, rate) {
        super(name, price, stock);
        this.rate = rate;
    }
    finalPrice() {                           // 부모 결과를 받아서 할인 적용
        return Math.round(super.finalPrice() * (1 - this.rate));
    }
    describe() {                             // 부모 결과를 받아서 일부만 교체
        return super.describe().replace('[일반]', '[할인 ' + Math.round(this.rate * 100) + '%]');
    }
}
```

### 6-3. 다형성 · 예외 처리 · 캡슐화 확인

```js
const keyboard = new Product('키보드', 59000, 5);
const lecture  = new DigitalProduct('JS 강의 영상', 33000, 1200);
const monitor  = new SaleProduct('모니터', 219000, 3, 0.2);

// 다형성 : 같은 describe() 호출, 결과는 각 클래스에 맞게
[keyboard, lecture, monitor].forEach(item => console.log(item.describe()));
// [일반] 키보드 59,000원
// [디지털] JS 강의 영상 33,000원 · 1200MB
// [할인 20%] 모니터 175,200원

const paid = keyboard.sell(2);
console.log('키보드 2개 판매 : ' + won(paid) + ' · 남은 재고 ' + keyboard.stock);   // 118,000원 · 3

try {
    keyboard.sell(10);
} catch (err) {
    console.log('판매 실패 : ' + err.message);    // 키보드 재고 부족 (요청 10 / 재고 3)
}

console.log('모니터 1개 판매 : ' + won(monitor.sell(1)));   // 175,200원 (할인가)

keyboard.stock = 100;                    // setter 가 없으니 무시됨
console.log(keyboard.stock);             // 3
// keyboard.#stock                       // ❌ SyntaxError : 클래스 밖에서 접근 불가

Object.keys(keyboard);                   // ['name', 'price'] ← #stock 은 안 보임
monitor instanceof Product;              // true ← 자식은 부모의 instanceof 도 true
```

| 부모 메서드 사용 | 쓰는 곳 |
|---|---|
| `super(...)` | 자식 constructor 안 (this 보다 먼저) |
| `super.메서드()` | 자식 메서드 안에서 부모 버전 결과를 재사용 |

### 💡 생각해 보기

1. **describe 에서 `this.price`를 썼다면** → 모니터가 `[할인 20%] 모니터 219,000원`으로 나온다. 할인 전 가격이 찍힘. `this.finalPrice()`를 써야 자식의 오버라이딩이 반영된다.
2. **throw 대신 `return 0`** → 호출한 쪽은 "0원어치 팔렸다"로 받아들여 그냥 진행. 실패를 **놓치는 조용한 버그**가 생긴다. throw 는 처리하지 않으면 멈추니 실패를 무시할 수 없다.

---

## 7. 종합 프로젝트 — 도서 대출 관리 (10)

> 파일 구성: `10_library_project.html`(화면 뼈대) + `style.css` + `lib.js`(로직)

### 7-1. 전체 구조

```
[이벤트] submit / input / click
     │
     ▼
library.add / borrow / giveBack / reset   ← Library : 데이터 규칙 (Book 배열 관리)
     │   └─ save() → localStorage (JSON 문자열)
     ▼
show(메시지) → render()                    ← 데이터 → HTML, 화면을 통째로 다시 그림
```

### 7-2. Book · Library 핵심

```js
class Book {
    constructor({ id, title, author, borrower = null }) {   // 객체 하나로 받기 (구조 분해 + 기본값)
        Object.assign(this, { id, title, author, borrower });
    }
    get isBorrowed() { return this.borrower !== null; }
}

class Library {
    constructor(key) {
        this.key = key;
        this.books = this.load();
    }

    load() {
        try {
            const saved = JSON.parse(localStorage.getItem(this.key) ?? 'null');
            return (saved ?? SEED).map(data => new Book(data));   // ⭐ 일반 객체 → Book 인스턴스로 복원
        } catch {
            return SEED.map(data => new Book(data));              // 저장값이 깨졌으면 처음 데이터로
        }
    }

    save() { localStorage.setItem(this.key, JSON.stringify(this.books)); }

    add(rawTitle, rawAuthor) {
        const title = rawTitle.trim(), author = rawAuthor.trim();
        if (!title || !author) return '제목과 저자를 입력하세요';
        if (this.books.some(b => b.title === title)) return '이미 등록된 도서입니다';
        const nextId = Math.max(0, ...this.books.map(b => b.id)) + 1;   // 가장 큰 id + 1
        this.books.push(new Book({ id: nextId, title, author }));
        this.save();
        return '등록 완료 : ' + title;
    }

    get stats() {
        const total = this.books.length;
        const borrowed = this.books.filter(b => b.isBorrowed).length;
        return { total, borrowed, available: total - borrowed };
    }
    // borrow(id, name) / giveBack(id) / search(keyword) / reset() 도 같은 패턴 :
    // 검사 → 실패면 문구 return → 성공이면 데이터 변경 → save() → 완료 문구 return
}
```

> 💡 **왜 `new Book(data)`로 복원할까?** `JSON.stringify`는 **데이터만** 저장한다. 꺼낸 값은 일반 객체라서 `isBorrowed` getter 가 없다 → `new Book()`으로 다시 감싸야 class 기능을 쓸 수 있다.

### 7-3. 화면 그리기 · 이벤트 위임

```js
function render() {
    const list = library.search($('keyword').value);
    $('book-list').innerHTML = list.map(bookItem).join('');   // bookItem : 책 → <li> 문자열 (escapeHtml 적용)
    const { total, borrowed, available } = library.stats;
    $('stats').textContent = `전체 ${total}권 · 대출 중 ${borrowed}권 · 대출 가능 ${available}권`;
}

// 버튼마다 리스너 X → 부모 #book-list 하나에만 (render 로 버튼이 새로 생겨도 동작)
$('book-list').addEventListener('click', e => {
    const button = e.target.closest('button[data-action]');   // 눌린 곳에서 가장 가까운 버튼
    if (!button) return;
    const id = Number(button.dataset.id);                     // data-id 는 문자열 → 숫자로
    const { action } = button.dataset;                        // data-action="borrow|return"
    if (action === 'borrow') show(library.borrow(id, $('borrower').value));
    if (action === 'return') show(library.giveBack(id));
});
```

| 이벤트 | 대상 | 처리 |
|---|---|---|
| `submit` | `#book-form` | `e.preventDefault()`(새로고침 막기) → `add` → 성공 시 `form.reset()` |
| `input` | `#keyword` | 글자 칠 때마다 `render()` (검색) |
| `click` | `#book-list` | 이벤트 위임으로 대출 / 반납 |
| `click` | `#reset` | `localStorage.removeItem` → SEED 4권으로 |

- 사용자 입력(제목, 대출자 이름)을 `innerHTML`에 그대로 넣으면 `<script>` 같은 코드가 실행될 수 있다 → `escapeHtml`로 바꿔서 넣는다 (XSS 방지)

---

## 8. (참고) React와 오늘 내용의 연결

| React 특징 | 설명 |
|---|---|
| 컴포넌트 | 헤더·버튼·카드를 독립 부품으로 만들어 재사용 (버튼 하나 고치면 전체 반영) |
| 데이터 중심 업데이트 | state만 바꾸면 화면이 자동으로 다시 그려짐 |
| 가상 DOM | 메모리의 가짜 화면에서 바뀐 부분만 계산 → 실제 화면엔 최소한만 교체 |
| 생태계 | 자료·라이브러리·채용이 많고, React Native로 모바일 앱까지 |

> 🔗 React는 state의 **주소가 바뀌었는지**로 변경을 판단한다.
> 그래서 오늘 배운 `[...arr, x]`, `map + {...m}`, `filter` 같은 **불변 업데이트**가 React의 핵심 규칙이 된다.

---

## 9. 오늘 배운 전체 흐름 한눈에 보기

```js
// =====================================================================
// [1] 참조와 복사 — 원시값은 "값", 객체는 "주소"가 복사된다
// =====================================================================
let a = 10;
let b = a;          // 숫자 10 자체가 복사됨
b = 20;
console.log('a = ' + a + ', b = ' + b);       // a = 10, b = 20

const p1 = { name: '마우스', price: 29000 };
const p2 = p1;      // 참조 할당 : 새 객체 X, 같은 주소를 가리킴
p2.price = 0;       // p2로 바꿨지만 같은 객체이므로 p1도 바뀜
console.log('p1.price = ' + p1.price);        // 0
console.log('p1 === p2 : ' + (p1 === p2));    // true  — 같은 주소
console.log({ x: 1 } === { x: 1 });           // false — {}마다 새 객체(다른 주소)

const user = { name: '김민준', address: { city: '서울' } };

// 얕은 복사 : 겉 한 겹만 새로, 안쪽 address는 주소 공유
const copy = { ...user };
copy.name = '이서연';            // 겉 속성 → 원본 영향 없음
copy.address.city = '부산';      // 중첩 객체 → 원본 user.address도 바뀜
console.log(user.name, user.address.city);            // 김민준 부산

// 깊은 복사 : 안쪽까지 전부 새로 → 완전히 독립
const deep = structuredClone(user);
deep.address.city = '대구';
console.log(user.address.city, deep.address.city);    // 부산 대구

// const 는 재할당만 막는다 (주소 고정), 내부 속성 수정은 가능
const settings = { volume: 5 };
settings.volume = 8;                                  // OK
// settings = {};                                     // TypeError

// Object.freeze : 내부 속성 수정까지 막음 (얕은 동결)
const config = Object.freeze({ theme: 'dark' });
config.theme = 'light';                               // 무시됨
console.log(config.theme, Object.isFrozen(config));   // dark true


// =====================================================================
// [2] 구조 분해 · 전개 · 단축 속성 — 필요한 것만 꺼내고, 짧게 만들기
// =====================================================================
const order = {
    id: 'A-101',
    customer: { name: '박도윤', grade: 'VIP' },
    items: ['키보드', '마우스', '패드'],
    total: 118000
};

const { id, total } = order;                          // 키 이름이 같아야 꺼내진다
const { total: amount, coupon = '없음' } = order;     // : 이름 바꾸기 / = 기본값(undefined일 때만)
const { customer: { name, grade } } = order;          // 중첩 구조 분해
const [first, ...others] = order.items;               // 배열은 순서 기준 + 나머지(rest)
const { items, ...summary } = order;                  // 객체 rest : items 를 뺀 나머지
console.log(id, amount, coupon, name, grade);         // A-101 118000 없음 박도윤 VIP
console.log(first, others.length, Object.keys(summary));   // 키보드 2 ['id','customer','total']

// 옵션 객체 패턴 : 매개변수를 구조 분해 + 기본값, 끝의 = {} 로 인자 없는 호출 대비
function createButton({ text = '확인', color = 'blue', size = 'md' } = {}) {
    return '[' + size + '] ' + text + ' (' + color + ')';
}
console.log(createButton({ text: '저장', color: 'green' }));   // [md] 저장 (green)
console.log(createButton());                                   // [md] 확인 (blue)

// 설정 병합 : 뒤에 오는 객체가 앞의 값을 덮어쓴다 → 사용자 설정을 뒤에!
const defaults = { theme: 'light', fontSize: 14, autosave: true };
const userOptions = { fontSize: 18 };
const options = { ...defaults, ...userOptions };      // defaults 원본은 그대로, 새 객체 생성
console.log(JSON.stringify(options));                 // {"theme":"light","fontSize":18,"autosave":true}

// 단축 속성(age) + 계산된 속성 이름(['is'+'Adult'])
const age = 24;
const member = { name: '최하은', age, ['is' + 'Adult']: age >= 19 };
console.log(JSON.stringify(member));                  // {"name":"최하은","age":24,"isAdult":true}


// =====================================================================
// [3] 객체 배열 CRUD — 원본을 고치지 않고 "새 배열"로 교체 (불변 업데이트)
// =====================================================================
let nextId = 4;
let members = [
    { id: 1, name: '김민준', email: 'minjun@test.com',  active: true },
    { id: 2, name: '이서연', email: 'seoyeon@test.com', active: true },
    { id: 3, name: '박도윤', email: 'doyun@test.com',   active: false }
];

// Create : 중복 검사(some) → 새 배열 [...기존, 새것]
function addMember(name, email) {
    if (members.some(m => m.email === email)) {
        console.log(`추가 실패 : 이미 등록된 이메일 (${email})`);
        return null;
    }
    const newMember = { id: nextId++, name, email, active: true };  // id는 재사용하지 않고 계속 증가
    members = [...members, newMember];
    return newMember;
}

// Read : 하나는 find (없으면 undefined → ?? 로 null)
const findMember = id => members.find(m => m.id === id) ?? null;

// Update : map 으로 길이 유지, 해당 회원만 { ...기존, ...변경 } 새 객체로
function updateMember(id, changes) {
    members = members.map(m => (m.id === id ? { ...m, ...changes } : m));
    return findMember(id);
}

// Delete : filter 로 그 id 만 뺀 새 배열, 길이가 줄었으면 true
function deleteMember(id) {
    const before = members.length;
    members = members.filter(m => m.id !== id);
    return members.length !== before;
}

const added = addMember('최하은', 'haeun@test.com');
console.log('추가 : ' + added.id + '번 ' + added.name);            // 추가 : 4번 최하은
addMember('중복회원', 'minjun@test.com');                           // 추가 실패 : ...

const beforeArr = members;                                         // 수정 전 배열 주소 보관
const updated = updateMember(3, { name: '박도윤(복귀)', active: true });
console.log('수정 : 3번 → ' + updated.name + ' · ' + (updated.active ? '활성' : '휴면'));
console.log('수정 전 배열의 3번 이름 : ' + beforeArr.find(m => m.id === 3).name);  // 박도윤 (옛 배열 그대로)

console.log('삭제 2번 : ' + deleteMember(2));      // true
console.log('삭제 99번 : ' + deleteMember(99));    // false
console.log('조회 4번 : ' + findMember(4).name + ' / 조회 2번 : ' + findMember(2));   // 최하은 / null

const actives = members.filter(m => m.active);     // Read(여러 개) : filter
console.log('활성 회원 ' + actives.length + '명 : ' + actives.map(m => m.name).join(', '));
console.table(members);


// =====================================================================
// [4] JSON · API 데이터 변환 — 문자열 ↔ 객체, 화면용 데이터 만들기
// =====================================================================
const responseText = '{"status":"ok","data":{"orders":[' +
    '{"id":1,"user":{"name":"김철수","address":{"city":"서울"}},"items":[{"name":"키보드","price":59000,"qty":1},{"name":"마우스","price":29000,"qty":2}],"coupon":null},' +
    '{"id":2,"user":{"name":"이영희"},"items":[{"name":"모니터","price":219000,"qty":1}],"coupon":{"code":"WELCOME","rate":0.1}},' +
    '{"id":3,"user":{"name":"박민수","address":{"city":"부산"}},"items":[{"name":"USB 케이블","price":5000,"qty":3}]}' +
    ']}}';

let res;
try {
    res = JSON.parse(responseText);             // 서버 문자열 → JS 객체 (깨진 문자열이면 SyntaxError)
} catch (err) {
    console.log('응답 형식 오류 : ' + err.message);
}
const orders = res.data.orders;
console.log('응답 상태 : ' + res.status + ' · 주문 ' + orders.length + '건');

// 없을 수도 있는 값 : ?. 로 멈추고 ?? 로 기본값
const cityOf = o => o.user.address?.city ?? '주소 미등록';
orders.forEach(o => console.log(o.id + '번 ' + o.user.name + ' · ' + cityOf(o)));

// 화면용 데이터로 변환 : map(모양 바꾸기) + reduce(합계)
const rows = orders.map(o => {
    const 금액 = o.items.reduce((s, it) => s + it.price * it.qty, 0);
    const 할인 = Math.round(금액 * (o.coupon?.rate ?? 0));     // 쿠폰 null/없음 → 0
    const 수량 = o.items.reduce((s, it) => s + it.qty, 0);
    return { 주문번호: o.id, 고객: o.user.name, 상품수: 수량 + '개', 금액, 할인, 결제: 금액 - 할인 };
});
console.table(rows);

// 그룹별 집계 : reduce 초기값 {} → 도시를 키로 결제 금액 누적
const byCity = orders.reduce((acc, o, i) => {
    const city = cityOf(o);
    acc[city] = (acc[city] || 0) + rows[i].결제;
    return acc;
}, {});
console.log('도시별 결제 : ' + JSON.stringify(byCity));

// 서버로 보낼 데이터 : 객체 → 문자열
const payload = { count: rows.length, total: rows.reduce((s, r) => s + r.결제, 0) };
console.log('전송 데이터 : ' + JSON.stringify(payload));   // {"count":3,"total":329100}

// JSON 복사의 한계 vs structuredClone
const withDate = { at: new Date('2026-12-15T00:00:00Z'), memo: undefined };
const copied = JSON.parse(JSON.stringify(withDate));   // Date → 문자열, undefined 속성 삭제
const cloned = structuredClone(withDate);              // 둘 다 그대로 유지
console.log(typeof copied.at, 'memo' in copied);       // string false
console.log(typeof cloned.at, 'memo' in cloned);       // object true


// =====================================================================
// [5] 생성자 함수와 class — 같은 모양의 객체를 찍어 내기
// =====================================================================
const won = n => n.toLocaleString('ko-KR') + '원';

// 생성자 함수 : new 가 빈 객체를 만들고 this 로 연결 → 자동 return
function Item(name, price) {
    this.name = name;
    this.price = price;
}
Item.prototype.label = function () {             // 공통 메서드는 prototype 에 한 번만 (메모리 절약)
    return this.name + ' ' + won(this.price);
};
const it = new Item('마우스', 29000);
console.log(it.label(), Object.keys(it));        // 마우스 29,000원 ['name','price'] — label 은 prototype 에

// class : 위와 같은 일을 읽기 쉽게
class Member {
    constructor(name, email, point = 0) {
        this.name = name;
        this.email = email;                      // setter 를 거쳐 유효성 검사
        this.point = point;
    }
    addPoint(n) { this.point += n; return this; }            // return this → 체이닝
    get grade() {                                            // 읽을 때마다 계산 → 항상 point 와 일치
        return this.point >= 1000 ? 'GOLD' : this.point >= 500 ? 'SILVER' : 'BASIC';
    }
    set email(value) {                                       // 잘못된 값은 저장하지 않음
        if (!value.includes('@')) { console.log('잘못된 이메일 : ' + value); return; }
        this._email = value;                                 // 실제 저장은 _email (같은 이름이면 무한 호출)
    }
    get email() { return this._email; }
    static compare(a, b) { return b.point - a.point; }      // 클래스에 붙는 메서드 (정렬 콜백)
}

const mem1 = new Member('김민준', 'minjun@test.com').addPoint(300).addPoint(400);
mem1.email = 'wrong-email';                                  // 경고만 출력, 기존 이메일 유지
const mem2 = new Member('이서연', 'seoyeon@test.com', 1200);
const mem3 = new Member('박도윤', 'doyun@test.com', 100);
console.log([mem1, mem2, mem3].sort(Member.compare).map(m => m.name + '(' + m.grade + ')').join(' > '));
// 이서연(GOLD) > 김민준(SILVER) > 박도윤(BASIC)
console.log(mem1 instanceof Member, typeof Member);         // true 'function'


// =====================================================================
// [6] 상속 · #private · 다형성 · 예외 처리
// =====================================================================
class Product {
    #stock;                                      // 클래스 밖에서는 읽기·쓰기 불가
    constructor(name, price, stock) {
        this.name = name;
        this.price = price;
        this.#stock = stock;
    }
    get stock() { return this.#stock; }          // setter 없음 → 읽기 전용
    finalPrice() { return this.price; }
    describe() { return '[일반] ' + this.name + ' ' + won(this.finalPrice()); }   // 자식의 finalPrice 가 불림
    sell(qty) {
        if (qty > this.#stock) {                 // 잘못된 요청은 return 0 이 아니라 throw 로 알린다
            throw new Error(`${this.name} 재고 부족 (요청 ${qty} / 재고 ${this.#stock})`);
        }
        this.#stock -= qty;
        return this.finalPrice() * qty;
    }
}

class DigitalProduct extends Product {
    constructor(name, price, fileSizeMB) {
        super(name, price, Infinity);            // 부모 constructor 먼저 (this 쓰기 전에 필수)
        this.fileSizeMB = fileSizeMB;
    }
    describe() {                                 // 오버라이딩 : 통째로 새로
        return '[디지털] ' + this.name + ' ' + won(this.finalPrice()) + ' · ' + this.fileSizeMB + 'MB';
    }
}

class SaleProduct extends Product {
    constructor(name, price, stock, rate) {
        super(name, price, stock);
        this.rate = rate;
    }
    finalPrice() { return Math.round(super.finalPrice() * (1 - this.rate)); }       // 부모 결과 + 할인
    describe() { return super.describe().replace('[일반]', '[할인 ' + Math.round(this.rate * 100) + '%]'); }
}

const keyboard = new Product('키보드', 59000, 5);
const lecture  = new DigitalProduct('JS 강의 영상', 33000, 1200);
const monitor  = new SaleProduct('모니터', 219000, 3, 0.2);

[keyboard, lecture, monitor].forEach(item => console.log(item.describe()));   // 다형성 : 같은 이름, 다른 결과

console.log('키보드 2개 판매 : ' + won(keyboard.sell(2)) + ' · 남은 재고 ' + keyboard.stock);
try {
    keyboard.sell(10);                           // 재고 3 < 10 → throw
} catch (err) {
    console.log('판매 실패 : ' + err.message);
}
console.log('모니터 1개 판매 : ' + won(monitor.sell(1)));   // 175,200원 — 할인가 적용
keyboard.stock = 100;                            // setter 없음 → 무시
console.log(keyboard.stock, Object.keys(keyboard), monitor instanceof Product);   // 3 ['name','price'] true


// =====================================================================
// [7] 종합 — class + 객체 배열 + JSON + localStorage + 단방향 render
// =====================================================================
const SEED = [
    { id: 1, title: '모던 자바스크립트 Deep Dive', author: '이웅모' },
    { id: 3, title: '클린 코드', author: '로버트 C. 마틴' }
];

class Book {
    constructor({ id, title, author, borrower = null }) {     // 객체 하나로 받기 (구조 분해)
        Object.assign(this, { id, title, author, borrower });
    }
    get isBorrowed() { return this.borrower !== null; }
}

class Library {
    constructor(key) { this.key = key; this.books = this.load(); }

    load() {                                     // 문자열 → 객체 → Book 인스턴스로 복원 (getter 되살리기)
        try {
            const saved = JSON.parse(localStorage.getItem(this.key) ?? 'null');
            return (saved ?? SEED).map(data => new Book(data));
        } catch {
            return SEED.map(data => new Book(data));
        }
    }
    save() { localStorage.setItem(this.key, JSON.stringify(this.books)); }   // localStorage 는 문자열만

    borrow(id, rawName) {                        // 검사 → 실패 문구 return / 성공 → 변경 → save → 완료 문구
        const book = this.books.find(b => b.id === id);
        const name = rawName.trim();
        if (!name) return '대출자 이름을 입력하세요';
        if (book.isBorrowed) return '이미 대출 중인 도서입니다';
        book.borrower = name;
        this.save();
        return '대출 완료 : ' + book.title + ' → ' + name;
    }

    get stats() {
        const total = this.books.length;
        const borrowed = this.books.filter(b => b.isBorrowed).length;
        return { total, borrowed, available: total - borrowed };
    }
}

const library = new Library('library-books');

// 화면 : 데이터 → HTML. 데이터가 바뀌면 render() 로 통째로 다시 그린다
function render() {
    document.getElementById('book-list').innerHTML = library.books.map(b => `
        <li>${b.title}
            ${b.isBorrowed ? `대출 중 (${b.borrower})` : `<button data-action="borrow" data-id="${b.id}">대출</button>`}
        </li>`).join('');                        // 실제 코드에서는 사용자 입력에 escapeHtml 적용 (XSS 방지)
    const { total, borrowed, available } = library.stats;
    document.getElementById('stats').textContent = `전체 ${total}권 · 대출 중 ${borrowed}권 · 대출 가능 ${available}권`;
}

// 이벤트 위임 : 부모 하나에 리스너 → closest 로 버튼 찾기 → dataset 으로 id · action 읽기
document.getElementById('book-list').addEventListener('click', e => {
    const button = e.target.closest('button[data-action]');
    if (!button) return;
    const message = library.borrow(Number(button.dataset.id), document.getElementById('borrower').value);
    document.getElementById('message').textContent = message;
    render();
});

render();
```
