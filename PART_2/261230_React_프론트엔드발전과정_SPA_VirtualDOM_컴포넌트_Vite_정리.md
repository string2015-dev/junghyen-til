# 261230 프론트엔드 발전과정 · SPA · React 소개 · Vite 환경설정 정리

> 흐름: 웹의 구성 요소 → 프론트엔드 발전과정 → 명령형과 선언형 → SPA → React → Vite로 첫 프로젝트
> **한 줄 요약**: 화면을 직접 고치던 방식(명령형)에서, 데이터(상태)만 바꾸면 화면이 따라오는 방식(선언형, React)으로 발전했다.

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| 클라이언트 / 서버 사이드 | 브라우저에서 입력에 바로 반응 / 요청을 처리하고 데이터를 가공 |
| DOM | 브라우저가 HTML을 읽어 메모리에 만든 트리 구조 객체 |
| Ajax | 새로고침 없이 서버와 데이터를 주고받는 기술 |
| MPA / SPA | 이동할 때마다 HTML 전체를 새로 받음 / 한 페이지에서 필요한 부분만 교체 |
| 모듈 / 의존성 | 재사용하려고 나눈 코드 파일 / 다른 모듈이 먼저 있어야 하는 관계 |
| 번들러 | 의존 관계를 분석해 여러 모듈을 묶는 도구 (Webpack, Rollup) |
| 트랜스파일러 | 최신 JS를 구형 브라우저용 문법으로 바꾸는 도구 (Babel) |
| 패키지 매니저 | 라이브러리 설치와 버전 관리를 자동화하는 도구 (npm) |
| 템플릿 엔진 | HTML 틀에 데이터를 끼워 완성된 HTML을 만드는 도구 (EJS, Jinja) |
| 명령형 / 선언형 | 어떻게(HOW) 할지 지시 / 무엇(WHAT)을 원하는지 정의 |
| 코드 스플리팅 / 지연 로딩 | 코드를 여러 조각으로 나눔 / 필요할 때 받음 |
| 부수 효과 | 함수가 값을 돌려주는 것 외에 함수 바깥과 영향을 주고받는 일 |
| React | 웹과 네이티브 UI를 만드는 자바스크립트 라이브러리 |
| Virtual DOM | 이전 화면과 비교해 달라진 부분을 찾는 데 쓰는 가상의 DOM |
| 컴포넌트 | 화면을 이루는 재사용 가능한 조각 |
| 상태(state) | 바뀌면 화면도 다시 그려지는 데이터 |
| Vite / HMR | 빠른 개발 서버와 빌드 도구 / 새로고침 없이 바뀐 모듈만 교체 |

---

## 1. 웹 애플리케이션의 구성 요소

```text
[클라이언트] ──요청──→ [서버] ──조회·저장──→ [데이터베이스]
  화면 표시  ←──응답──  로직 처리 ←───결과────
```

- **클라이언트 사이드(프론트엔드)**: 사용자의 입력에 반응하고 화면을 그린다.
- **서버 사이드(백엔드)**: DB나 외부 API에서 데이터를 가져와 가공하고, 요청에 맞는 응답을 보낸다.
- **HTML과 DOM은 다르다**: HTML은 텍스트 파일이고, DOM은 자바스크립트가 다룰 수 있게 브라우저가 만든 객체다.
- **기술과 도구**: 기술은 문제를 푸는 원리와 방법이고, 도구는 그것을 바로 쓸 수 있게 구현한 프로그램이다.

---

## 2. 프론트엔드 발전과정

각 단계는 앞 단계의 불편을 줄이려고 나왔다. 실제로는 시기가 겹치므로 "문제 → 해결"로 기억한다.

| 불편했던 점 | 등장한 해결책 | 남은 문제 |
|---|---|---|
| 화면에 DB 데이터를 넣어야 함 | 템플릿 엔진 | 서버가 매번 HTML을 조립, 전체 새로고침 |
| 작은 변경에도 전체 새로고침 | Ajax | 다른 페이지로 가려면 여전히 서버에 요청 |
| 브라우저마다 DOM API가 다름 | jQuery | 앱이 커지면 DOM 조작 코드가 흩어짐 |
| 여러 페이지에서 같은 코드를 반복 | 모듈 | 로드 순서(의존성) 관리, 파일 요청 증가 |
| 모듈 순서를 사람이 맞춰야 함 | 번들러 | 묶은 파일이 커짐 → 코드 스플리팅 |
| 최신 문법이 구형 브라우저에서 안 됨 | 트랜스파일러 | |
| 라이브러리를 직접 내려받고 버전 관리 | npm | |
| 데이터와 화면이 어긋나는 버그 | React, Vue | 내부 원리를 모르면 디버깅이 어려움 |

### 번들러가 하는 일

A를 쓰려면 D가, D를 쓰려면 C가, C를 쓰려면 B가 필요하면 `B → C → D → A` 순서로 불러와야 한다. 번들러가 이 순서를 자동으로 맞춘다.

- 배포할 때는 안 쓰는 코드를 빼고(트리 셰이킹), 큰 코드를 나눈다(코드 스플리팅).

---

## 3. 명령형과 선언형

버튼을 누르면 할 일을 추가하는 같은 기능이다.

**명령형**: DOM을 찾고 → 만들고 → 붙이고 → 비운다.

```js
function addTodo() {
  const input = document.getElementById('todoInput');   // 1. 찾는다
  const li = document.createElement('li');              // 2. 만든다
  li.textContent = input.value;
  document.getElementById('todoList').appendChild(li);  // 3. 붙인다
  input.value = '';                                     // 4. 비운다
}
```

**선언형**: 상태만 바꾸면 React가 화면을 갱신한다.

```jsx
const addTodo = () => {
  setTodos([...todos, newTodo]);   // 목록 상태 변경
  setNewTodo('');                  // 입력 상태 변경
};
// 화면은 "todos가 이렇게 보인다"고 선언만 한다
<ul>{todos.map((todo, index) => <li key={index}>{todo}</li>)}</ul>
```

| | 명령형 (HOW) | 선언형 (WHAT) |
|---|---|---|
| 개발자가 하는 일 | 화면을 바꾸는 단계를 모두 작성 | 상태와 화면 모습을 정의 |
| 화면을 맞추는 책임 | 개발자 | React |
| 장점 | 직관적이고 세밀한 제어 가능 | 간결하고 재사용과 유지보수가 쉬움 |
| 단점 | 커질수록 상태 추적이 어려움 | 내부 원리를 모르면 디버깅이 어려움 |
| 예 | 순수 JS, jQuery | React, Vue, HTML |

---

## 4. SPA

1. URL이 달라도 서버는 보통 같은 `index.html` 을 보낸다.
2. 브라우저가 번들된 JS를 실행해 화면을 그린다.
3. 이후에는 필요한 데이터만 비동기로 받아 바뀐 부분만 다시 그린다.

| | SPA | MPA |
|---|---|---|
| 페이지 이동 | 필요한 부분만 교체 | HTML 전체를 새로 요청 |
| 첫 로딩 | 받을 코드가 많아 느려질 수 있음 | 그 페이지에 필요한 것만 받음 |
| 이동 후 | 빠르고 부드러움 | 매번 새로고침 |
| 검색엔진 최적화(SEO) | 추가 작업이 필요할 수 있음 | 완성된 HTML이 와서 유리 |

- **첫 로딩이 느린 문제**는 코드 스플리팅과 지연 로딩으로 줄인다. 한 번 받은 파일은 캐시에서 다시 쓴다.
- **생산성**: 프론트는 화면, 백엔드는 API로 역할이 나뉘고, 선언형 코드로 시제품을 빨리 만든다.

### 부수 효과 (Side effect)

전역 객체 수정, DOM 직접 조작, API 호출, 파일이나 DB 변경이 해당한다. 결과를 예측하기 어렵게 만든다. React가 DOM 조작을 맡으면 개발자가 직접 일으키는 부수 효과가 줄어든다.

---

## 5. React

### 라이브러리와 프레임워크

차이는 **프로그램의 흐름을 누가 제어하는가**다.

- **라이브러리(React)**: 개발자가 흐름을 정하고, 필요한 기능을 가져다 쓴다.
- **프레임워크(Vue, AngularJS)**: 프레임워크가 정한 틀에 맞춰 코드를 채운다.

### Virtual DOM이 화면을 바꾸는 순서

```text
① 상태 변경 ────→ ② 차이 계산 ──────→ ③ 다시 그리기
 (State Change)    (Compute Diff)      (Re-render)
 데이터가 바뀜     이전 화면과 비교    달라진 부분만 실제 DOM에 반영
```

### 컴포넌트와 재사용성

여행 사이트에서 모양이 같은 여행지 카드 4장은 `PlaceCard` 하나를 4번 쓴 것이다. 전체 페이지 `App` 도 작은 컴포넌트를 모은 컴포넌트다. 다른 모듈에 의존하지 않을수록 재사용하기 쉽다.

그 밖의 장점: 여러 기업과 재단의 지원, 큰 커뮤니티, React Native로 모바일 앱 개발 가능

---

## 6. Vite로 첫 프로젝트 만들기

Node.js 20.19 이상 또는 22.12 이상이 필요하다 (`node -v` 로 확인).

```bash
npm create vite@latest my-app -- --template react   # 프로젝트 생성
cd my-app                                           # 폴더로 이동
npm install                                         # 패키지 설치
npm run dev                                         # 개발 서버 실행 → http://localhost:5173
```

### 파일이 연결되는 순서

```text
index.html             main.jsx                    App.jsx
<div id="root"> ←── createRoot(root).render() ←── function App()
빈 틀                  App을 틀에 연결             화면을 만드는 컴포넌트
```

| 파일 | 역할 |
|---|---|
| `src/App.jsx` · `src/index.css` | 화면 컴포넌트 · 스타일 (주로 수정하는 곳) |
| `package.json` | 프로젝트 정보, 명령어, 필요한 패키지 목록 |
| `package-lock.json` | 설치된 정확한 버전 기록 (직접 수정하지 않음) |
| `vite.config.js` | Vite 설정 |
| `.oxlintrc.json` | 코드 실수를 찾는 린터 설정 |
| `.gitignore` | Git에 올리지 않을 목록 (`node_modules`, `dist` 등) |

### HMR 확인하기

버튼을 3번 누르고 `<h1>` 글자를 고쳐 저장하면, 제목만 바뀌고 숫자 3은 그대로다. 바뀐 모듈만 교체하고 상태는 유지하기 때문이다.

### create-react-app과 Vite

| | create-react-app | Vite |
|---|---|---|
| 상태 | 새 프로젝트에 권장하지 않음 | 활발히 개발 중 |
| 실행 | `npm start` | `npm run dev` |
| 주소 | `localhost:3000` | `localhost:5173` |
| 화면 파일 | `src/App.js` | `src/App.jsx` |

### 자주 만나는 문제

| 증상 | 해결 |
|---|---|
| `npm` 을 찾을 수 없음 | Node.js 설치 후 VS Code 다시 켜기 |
| `package.json` 을 찾을 수 없음 | `cd my-app` 으로 이동 |
| 주소가 5174로 나옴 | 5173이 사용 중. 터미널에 나온 주소로 접속 |
| 윈도우에서 스크립트 실행이 막힘 | 터미널을 Command Prompt로 변경 |

> **Next.js**: 화면과 서버 기능을 함께 개발하는 React 기반 프레임워크. 서버에서 HTML을 만들어 보내므로(SSR) SEO와 첫 화면 속도에 유리하다.

---

## 7. 생각해 보기

1. React 할 일 목록에서 `input` 과 `ul` 에 `id` 가 필요 없는 이유는?
2. SPA의 첫 로딩이 느려질 수 있는 이유와 해결 방법은?
3. `onClick={addTodo}` 를 `onClick={addTodo()}` 로 쓰면?

<details>
<summary>답 보기</summary>

1. DOM을 직접 찾지 않고, 상태를 바꾸면 React가 화면을 갱신하기 때문이다.
2. 묶은 코드가 크기 때문이다. 코드 스플리팅과 지연 로딩으로 나누어 받는다.
3. 클릭할 때가 아니라 화면을 그릴 때 바로 실행된다. 함수 자체를 넘겨야 한다.

</details>

---

## 8. 오늘 배운 전체 흐름 한눈에 보기

`src/App.jsx` 의 내용을 모두 지우고 붙여 넣은 뒤 `npm run dev` 로 실행한다. `main.jsx` 와 `index.css` 는 그대로 둔다.

```jsx
import { useState } from 'react'

// [1] 컴포넌트 : 화면 조각을 만드는 함수. 이름은 대문자로 시작한다
//     title, text 는 부모(App)가 넘겨준 값. 값만 바꿔 여러 번 재사용한다
function Card({ title, text }) {
  return (
    <section>
      <h3>{title}</h3>
      <p>{text}</p>
    </section>
  )
}

// [2] 카운터 : 상태가 바뀌면 화면이 따라 바뀌는 가장 작은 예
function Counter() {
  const [count, setCount] = useState(0) // [현재 값, 바꾸는 함수] = useState(처음 값)

  // 클릭 → setCount → 리액트가 Counter 를 다시 실행 → 이전 결과와 비교 → 바뀐 글자만 DOM 에 반영
  // onClick 에는 "실행 결과"가 아니라 "함수"를 넘긴다. 그래야 클릭했을 때 실행된다
  return <button onClick={() => setCount(count + 1)}>{count}번 눌렀어요</button>
}

// [3] 할 일 목록 : getElementById, createElement, appendChild 가 하나도 없다 (선언형)
function Todo() {
  const [todos, setTodos] = useState([])      // 목록
  const [newTodo, setNewTodo] = useState('')  // 입력 중인 글자

  const addTodo = () => {
    if (!newTodo.trim()) return               // 빈 값은 추가하지 않는다
    setTodos([...todos, newTodo])             // 기존 배열을 펼치고 뒤에 추가한 "새 배열"로 교체
    setNewTodo('')                            // 상태를 비우면 입력창도 비워진다
  }

  return (
    <div>
      {/* 입력창의 글자는 항상 newTodo 와 같다. 타이핑할 때마다 상태를 바꾼다 */}
      <input value={newTodo} onChange={(e) => setNewTodo(e.target.value)} />
      <button onClick={addTodo}>추가</button>
      <ul>
        {/* 배열의 항목마다 li 를 만든다. key 는 항목을 구분하는 이름표 */}
        {todos.map((todo, index) => (
          <li key={index}>{todo}</li>
        ))}
      </ul>
    </div>
  )
}

// [4] App : 작은 컴포넌트를 조립한 전체 페이지
function App() {
  const [page, setPage] = useState('home')    // 지금 보여줄 화면의 이름

  return (
    <main>
      <h1>나의 첫 리액트</h1>

      {/* [5] SPA : 메뉴를 눌러도 서버에 새 HTML 을 요청하지 않고 아래쪽만 바뀐다 */}
      <button onClick={() => setPage('home')}>소개</button>{' '}
      <button onClick={() => setPage('practice')}>실습</button>

      {/* [6] 선언형 : "page 가 이 값이면 이 화면" 이라고 결과만 적는다 */}
      {page === 'home' && (
        <>
          <Card title="SPA" text="한 페이지에서 필요한 부분만 바꾼다" />
          <Card title="컴포넌트" text="작은 조각을 조립해 화면을 만든다" />
        </>
      )}
      {page === 'practice' && (
        <>
          <h3>카운터</h3>
          <Counter />
          <h3>할 일 목록</h3>
          <Todo />
        </>
      )}
    </main>
  )
}

export default App // main.jsx 가 import 할 수 있게 내보낸다
```

실습 화면에서 숫자를 올린 뒤 소개로 갔다가 돌아오면 숫자가 0이 된다. 화면에서 사라진 컴포넌트의 상태는 함께 없어지기 때문이다.
