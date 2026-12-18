# 261217 자바스크립트 콜백 종합 실습 — 미니 쇼핑몰 (debounce · render · 클로저 · 이벤트 위임)

## 📌 오늘의 키워드

| 키워드 | 한 줄 정리 |
|---|---|
| **구조 먼저** | 기능을 만들 때 코드부터 짜지 않는다. 화면을 영역(컴포넌트)으로 나누고 각 영역의 역할을 먼저 정한다 |
| **state → 계산 → render** | 데이터(상태)를 바꾸면 render()가 그 상태로 화면을 다시 그린다 |
| **render()** | 데이터/상태를 바탕으로 화면(DOM)을 그리거나 갱신하는 함수 |
| **debounce** | 연달아 발생하는 이벤트를 묶어서, 마지막 이벤트 후 일정 시간이 지나면 **딱 한 번만** 실행 |
| **고차 함수** | 함수를 받아서 새 함수를 돌려주는 함수 (`debounce(fn, delay)`) |
| **클로저(closure)** | 함수가 자신이 만들어진 곳의 변수를 기억하는 것 |
| **SORTERS 객체** | 정렬 기준 이름 → 비교 콜백을 담아두는 객체 (if/switch 대신 조회) |
| **filter → filter → sort 체이닝** | 검색 → 카테고리 → 정렬을 순서대로 적용 |
| **map / reduce / find** | 카드 HTML 생성 / 합계·평균 계산 / id로 상품 찾기 |
| **이벤트 위임** | 버튼마다 리스너를 붙이지 않고 공통 부모 하나에만 붙여서 처리 |
| **data-* 속성** | `data-id="3"` → JS에서 `e.target.dataset.id`로 꺼냄 |

---

## 1. 화면을 볼 때 / 기능을 만들 때 — 구조 먼저

HTML을 보거나 기능을 만들 때 **코드부터 짜지 않는다.** 먼저 화면을 영역별로 쪼개고, 각 영역이 **어떤 역할(책임)** 을 가지는지 정리한다.

| 영역 | 요소 | 역할 |
|---|---|---|
| 검색창 | `#search` | 입력 → debounce 후 render |
| 카테고리 | `#category` | change → 즉시 render |
| 정렬 | `#sort` | change → 즉시 render |
| 요약 | `#summary` | 결과 개수 · 평균 가격 표시 |
| 상품 목록 | `#list` | 카드 출력 + [담기] 클릭 받기(위임) |
| 장바구니 | `#cart` | 담은 개수 · 합계 표시 |

### 전체 흐름

```
이벤트 → (debounce) → render → 배열 메서드(filter/sort/map/reduce) → 화면
```

---

## 2. render() — 상태가 바뀌면 화면을 다시 그린다

- **render()** : 데이터나 상태를 바탕으로 사용자가 볼 화면을 실제로 그리거나 갱신하는 함수
- **사용 이유** : 데이터 로직과 화면 출력의 책임을 분리 + 화면 동기화 자동화
  - DOM을 일일이 찾아서 고치지 않고, **상태만 바꾸고 render() 한 번** 호출하면 최신 화면이 일관되게 다시 만들어진다 → 유지보수 쉬움

> 💡 **render vs repaint**
> - `render()` : **우리가 만든 함수** — innerHTML/textContent로 DOM을 바꾼다
> - repaint(리페인트) : DOM이 바뀐 뒤 **브라우저가** 약속된 규칙대로 픽셀을 다시 칠하는 과정
> - 즉, 우리가 render()로 DOM을 바꾸면 → 브라우저가 알아서 repaint 한다

| 분야 | render의 모습 |
|---|---|
| 프론트엔드 라이브러리(React 등) | 상태가 바뀔 때마다 화면 구조를 반환, 바뀐 부분만 효율적으로 다시 그림 |
| 그래픽/게임 엔진 | 1초에 수십 번 반복 실행, 좌표·색상 변화를 계산해 캔버스에 계속 출력 |

---

## 3. debounce — 마지막 입력 후 한 번만 실행

연속 이벤트(키 입력 등)를 하나로 묶어서 **마지막 이벤트 후 delay(ms) 동안 추가 호출이 없을 때만** 실행.

```js
function debounce(fn, delay) {
    let timer;                          // 클로저로 기억되는 타이머 id
    return function (...args) {
        clearTimeout(timer);            // 이전 예약 취소
        timer = setTimeout(() => fn(...args), delay);  // 새로 예약
    };
}

$('search').addEventListener('input', debounce(render, 300));
```

- `clearTimeout + setTimeout` 조합이 핵심
- 빠르게 타이핑해도 → 멈춘 뒤 0.3초 후 **render 1번**

---

## 4. 클로저 — debounce가 timer를 기억하는 이유

> **클로저** : 내부 함수가 외부 함수의 변수를 기억해서, 외부 함수가 끝난 뒤에도 그 변수를 꺼내거나 바꿀 수 있게 해주는 것

- `debounce()`는 실행이 끝났지만, 반환된 함수는 `timer`를 계속 기억한다
- 그래서 입력이 올 때마다 **같은 timer** 를 취소하고 다시 걸 수 있다

| 쓰임 | 설명 | 예 |
|---|---|---|
| 상태 유지 | 최신 상태를 계속 기억 | 토글 on/off, 카운터 |
| 정보 은닉 | 외부에서 직접 못 건드리게 변수를 숨김 | 반환된 메서드로만 읽기/수정 |
| 함수 팩토리 · 디바운스 | 값을 미리 넣어 맞춤 함수 생성 / 타이머 id 숨겨서 기억 | `debounce(render, 300)` |

**왜 쓰나?** 전역 변수 남용을 막아 의도치 않은 변경 방지 → 데이터와 함수가 한 공간에 묶여 모듈화·유지보수가 쉬워진다.

> 오늘 실습의 3가지 핵심 : **클로저(debounce) · 렌더 함수 · 이벤트 위임**

---

## 5. SORTERS + getVisibleProducts — 콜백으로 계산하기

```js
const SORTERS = {
    'price-asc':  (a, b) => a.price - b.price,
    'price-desc': (a, b) => b.price - a.price,
    'rating':     (a, b) => (b.rating - a.rating) || (a.price - b.price)  // 평점 같으면 가격 낮은 순
};
```

- `SORTERS[$('sort').value]` 로 꺼냄 → `'default'`는 없으니 `undefined` → 정렬 안 함
- 검색 → 카테고리 → 정렬 순서로 **filter · filter · sort 체이닝**
- `[...list].sort()` : sort는 원본을 바꾸므로 복사본에서 정렬

---

## 6. 이벤트 위임 — 부모 하나에 리스너

[담기] 버튼은 render할 때마다 **새로 만들어진다** → 버튼마다 리스너를 붙이면 매번 다시 붙여야 함.
→ 바뀌지 않는 부모 `#list` 에 한 번만 붙이고, `e.target` 으로 누가 눌렸는지 판단.

```js
$('list').addEventListener('click', e => {
    if (!e.target.classList.contains('add-btn')) return;
    const id = Number(e.target.dataset.id);     // data-id는 문자열 → 숫자로
    cart.push(products.find(p => p.id === id));
});
```

---

## 7. 🤔 생각해 보기

1. **debounce 없이 연결하면?** '기계식 키보드' 입력 시 한글 조합(ㄱ→기→기ㄱ…) 단계마다 input 이벤트가 발생해 **10번 이상** render 실행. 서버에서 목록을 받아온다면 → 요청 폭주, 서버 부하, 응답 순서가 뒤바뀌어 엉뚱한 결과가 표시될 수 있음
2. **수량(qty) 관리** : 담을 때 이미 있는지 `find`로 확인 → 있으면 `qty++`, 없으면 `{...product, qty: 1}` push. 개수/합계는 `reduce`로 `qty`, `price * qty` 합산

---

## ✅ 완성 기준 체크

| 동작 | 결과 |
|---|---|
| 처음 | 8개 · 평균 97,500원 |
| '키보드' 검색 | 0.3초 뒤 2개 · 평균 67,000원 (render 1번) |
| 'usb' (소문자) | USB 메모리 64GB 1개 |
| 저장장치 + 가격 낮은 순 | USB 메모리 → 외장 SSD |
| 모니터 + '받침대' | 조건에 맞는 상품이 없습니다 |
| 기계식 키보드 · 무선 마우스 담기 | 장바구니 2개 · 합계 118,000원 |

---

## 🧩 전체 흐름 한눈에 보기 (완성 코드)

```html
<script>
    /* =========================================================
       0) 데이터(state) — 화면은 이 데이터를 "보여주기만" 한다
       ========================================================= */
    const products = [
        { id: 1, name: '기계식 키보드',   category: '주변기기', price: 89000,  rating: 4.8 },
        { id: 2, name: '무선 키보드',     category: '주변기기', price: 45000,  rating: 4.3 },
        { id: 3, name: '무선 마우스',     category: '주변기기', price: 29000,  rating: 4.5 },
        { id: 4, name: '27인치 모니터',   category: '모니터',   price: 259000, rating: 4.6 },
        { id: 5, name: '24인치 모니터',   category: '모니터',   price: 179000, rating: 4.2 },
        { id: 6, name: '외장 SSD 1TB',    category: '저장장치', price: 129000, rating: 4.7 },
        { id: 7, name: 'USB 메모리 64GB', category: '저장장치', price: 15000,  rating: 4.1 },
        { id: 8, name: '모니터 받침대',   category: '주변기기', price: 35000,  rating: 4.4 }
    ];
    const cart = [];                                              // 장바구니 상태
    const won = n => Math.round(n).toLocaleString('ko-KR') + '원'; // 89000 → "89,000원"
    const $ = id => document.getElementById(id);                  // id로 요소 찾기 단축 함수

    /* =========================================================
       1) debounce — 고차 함수 + 클로저
          · fn(함수)을 받아서 "새 함수"를 돌려준다 (고차 함수)
          · 돌려준 함수는 timer 변수를 계속 기억한다 (클로저)
          · 호출될 때마다 이전 예약을 취소 → 새로 예약
            ⇒ 마지막 호출 후 delay 동안 조용하면 fn 1번 실행
       ========================================================= */
    function debounce(fn, delay) {
        let timer;                                   // 외부에서 못 건드리는 숨겨진 상태
        return function (...args) {                  // 실제 이벤트 리스너가 될 함수
            clearTimeout(timer);                     // 직전 예약 취소
            timer = setTimeout(() => fn(...args), delay); // delay 후 실행 예약
        };
    }

    /* =========================================================
       2) SORTERS — 정렬 기준 이름 → 비교 콜백
          · sort의 비교 콜백: 음수면 a가 앞, 양수면 b가 앞
          · 'default'는 키가 없으므로 undefined → 정렬 안 함
       ========================================================= */
    const SORTERS = {
        'price-asc':  (a, b) => a.price - b.price,                 // 가격 낮은 순
        'price-desc': (a, b) => b.price - a.price,                 // 가격 높은 순
        'rating':     (a, b) => (b.rating - a.rating)              // 평점 높은 순
                               || (a.price - b.price)              //  └ 같으면(0) 가격 낮은 순
    };

    /* =========================================================
       3) 계산 — 현재 입력값(상태)으로 "보여줄 목록"을 만든다
          검색어 → 카테고리 → 정렬  (filter · filter · sort 체이닝)
       ========================================================= */
    function getVisibleProducts() {
        const keyword  = $('search').value.trim().toLowerCase();  // 공백 제거 + 소문자(대소문자 무시)
        const category = $('category').value;
        const sorter   = SORTERS[$('sort').value];               // 객체에서 비교 콜백 꺼내기

        let list = products
            .filter(p => p.name.toLowerCase().includes(keyword))           // ① 검색어 포함
            .filter(p => category === 'all' || p.category === category);   // ② 카테고리

        if (sorter) list = [...list].sort(sorter);   // ③ 정렬 (복사본 정렬 → 원본 보호)
        return list;
    }

    /* =========================================================
       4) render — 계산 결과를 화면에 그린다
          · map    : 상품 객체 → <li> HTML 문자열
          · reduce : 가격 합계 → 평균
          · 상태만 바꾸고 render()만 부르면 화면이 항상 최신으로 맞춰진다
       ========================================================= */
    function render() {
        const list = getVisibleProducts();

        // 목록 출력 (0개면 안내 문구)
        $('list').innerHTML = list.length === 0
            ? '<li class="empty">조건에 맞는 상품이 없습니다</li>'
            : list.map(p => `
                <li>
                    <div class="name">${p.name}</div>
                    <div class="meta">${p.category} · ${won(p.price)} · ★${p.rating}</div>
                    <button class="add-btn" data-id="${p.id}">담기</button>
                </li>`).join('');                    // 배열 → 하나의 문자열

        // 요약 출력
        if (list.length === 0) {
            $('summary').textContent = '검색 결과 0개';
        } else {
            const total = list.reduce((sum, p) => sum + p.price, 0);   // 합계 (초기값 0)
            $('summary').textContent =
                `검색 결과 ${list.length}개 · 평균 가격 ${won(total / list.length)}`;
        }

        console.log('render 실행');                  // debounce 효과 확인용
    }

    /* =========================================================
       5) 이벤트 연결
          · 검색: 타이핑마다 발생 → debounce로 300ms 묶기
          · 카테고리/정렬: 한 번 바뀌면 끝 → 즉시 render
          · render "실행"이 아니라 render "함수 자체"를 넘긴다 (콜백)
       ========================================================= */
    $('search').addEventListener('input', debounce(render, 300));
    $('category').addEventListener('change', render);
    $('sort').addEventListener('change', render);

    /* =========================================================
       6) 장바구니 — 이벤트 위임
          · [담기] 버튼은 render마다 새로 생기므로 버튼에 직접 붙이지 않음
          · 변하지 않는 부모 #list 하나에만 리스너 → e.target으로 판별
       ========================================================= */
    $('list').addEventListener('click', e => {
        if (!e.target.classList.contains('add-btn')) return;   // 버튼이 아니면 무시

        const id = Number(e.target.dataset.id);      // data-id="3" → "3" → 3
        const product = products.find(p => p.id === id);       // id로 상품 찾기
        cart.push(product);                          // 상태 변경

        const total = cart.reduce((sum, p) => sum + p.price, 0);
        $('cart').textContent = `장바구니 ${cart.length}개 · 합계 ${won(total)}`;
    });

    /* =========================================================
       7) 첫 화면 그리기 — 이벤트가 없어도 처음 한 번은 그려야 한다
       ========================================================= */
    render();

    /*  전체 흐름 정리
        [사용자 입력] → [이벤트] → (검색만 debounce) → render()
          → getVisibleProducts(): filter → filter → sort
          → map으로 HTML 생성, reduce로 평균 계산
          → DOM 갱신 → 브라우저가 repaint
        [담기 클릭] → #list가 위임으로 받음 → find → cart.push → reduce로 합계 표시
    */
</script>
```
