# 261126 FastAPI 라우팅 · 경로/쿼리 매개변수 · 타입 힌트 · HTTP 메서드 · Pydantic 정리

> 목표: 클라이언트의 HTTP 요청이 **어떤 URL → 어떤 함수**로 연결되는지(라우팅) 이해하고, URL·바디로 들어온 값을 **타입 힌트 + Pydantic** 으로 검증한다
> 흐름: 라우팅 → 경로/쿼리 매개변수 → 타입 힌트 → HTTP 메서드(CRUD) → Pydantic(검증·직렬화) → Field · 중첩 · List/Union · 제네릭
> 실행: `uvicorn main:app --reload` → `http://127.0.0.1:8000/docs`
> 큰 그림: **도구(FastAPI, Flask, Spring…)만 바뀔 뿐, 웹 서비스의 방식(요청 → 라우팅 → 처리 → 응답)은 똑같다**

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 정리 |
|---|---|
| **라우팅 / 라우터** | HTTP 요청을 알맞은 함수에 연결하는 일 / 그 연결을 담당하는 것 (= 안내 데스크) |
| **응답 2가지** | **JSON** (데이터만 돌려줌, API) · **HTML** (결과 값을 화면에 담아 돌려줌, 템플릿) |
| **엔드포인트** | 메서드 + 경로 한 쌍 (`GET /items/{item_id}`) = API 의 "창구" 하나 |
| **경로 매개변수** | `/items/{item_id}` — URL 경로 자체에 값. **필수**, 자원 하나를 식별 → **고유값(PK)** |
| **쿼리 매개변수** | `/items/?skip=0&limit=10` — `?key=value` 를 `&` 로 연결. **선택(기본값)**, 필터·정렬·페이지네이션 |
| **URL 값 = 문자열** | URL 로 온 값은 전부 문자열 → **타입 힌트**가 있어야 FastAPI 가 형변환·검증 |
| **타입 힌트** | `item_id: int` — FastAPI 가 이걸 보고 **요청 검증** + 요청/응답 타입 보장 + `/docs` 생성 |
| **422** | 타입·제약 검증 실패 → **함수 실행 전에** 거절 (Unprocessable Entity) |
| **HTTP 메서드** | GET 조회 · POST 생성 · PUT 전체 교체 · PATCH 일부 수정 · DELETE 삭제 → **CRUD** |
| **멱등성** | 같은 요청을 여러 번 보내도 결과(서버 상태)가 같은 성질 → 재시도해도 안전한가의 기준 |
| **요청 바디** | POST·PUT 에서 데이터를 URL 이 아니라 **본문(JSON)** 에 담아 보냄 |
| **Pydantic** | 타입 힌트 기반 **데이터 검증 + 직렬화** 라이브러리. FastAPI 의 핵심 |
| **검증 / 직렬화** | 들어온 데이터가 올바른지 확인 / 객체 ↔ JSON 변환해 시스템끼리 주고받게 함 |
| **BaseModel** | 상속해서 요청 바디의 "모양(테이블)" 정의 → 자동 검증·변환·문서화 |
| **Field()** | 필드 제약 조건: `...`(필수) · `min_length` · `gt` · `alias` · `pattern` |
| **중첩 · List · Union · 제네릭** | 모델 안의 모델 / 리스트 / 여러 타입 중 하나 / 타입 템플릿 `Generic[T]` |
| **curl** | 브라우저 없이 "요청만 보내는 전화기" (Client URL) |

---

## 1. 라우팅 — 요청을 함수에 연결

```
클라이언트 ── HTTP 요청 (GET /items/5) ──▶ 라우터(라우팅 표) ──▶ read_item(5) 실행
          ◀── 응답 (JSON 또는 HTML) ────────────────────────────┘
```

- 정해진 형식(HTTP)의 요청이 서버로 들어오면, **라우터**가 URL·메서드를 보고 담당 함수에 연결 → 함수가 **JSON 또는 HTML** 로 응답
- FastAPI 에서는 **데코레이터** 한 줄이 라우팅: `@app.get("/")` = "GET / 요청은 아래 함수 담당"
- 라우팅의 역할 = **URL 의 경로와 쿼리 스트링으로부터 정보를 수집**하는 것

```python
@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI"}   # dict → 자동 JSON
```

> 💡 (참고) 네트워크의 라우팅(패킷 경로 찾기, 11/20 수업)과 이름은 같다 — "목적지까지 길을 연결해 준다"는 개념이 웹 프레임워크 안으로 들어온 것

---

## 2. URL 에 값을 담아 보내는 2가지 방법

```
http://127.0.0.1:8000 /items/5          → 경로 매개변수   item_id = 5
http://127.0.0.1:8000 /items/?skip=2&limit=5  → 쿼리 매개변수  skip = 2, limit = 5
```

| | 경로 매개변수 (Path) | 쿼리 매개변수 (Query) |
|---|---|---|
| 형태 | `/items/{item_id}` | `/items/?skip=0&limit=10` |
| 비유 | 택배 송장의 "수취인" 칸 | 카페 주문서의 "옵션" 란 |
| 필수? | **필수** (없으면 다른 엔드포인트 / 404) | **선택** (기본값 사용) |
| 용도 | 특정 자원 **하나 식별** → 고유값(PK, UUID) | **필터링 · 정렬 · 페이지네이션** |
| 함수 쪽 | 중괄호 이름 = 매개변수 이름 | 경로에 없는 매개변수 + 기본값 |

- 경로 매개변수는 URL 의 일부로 쓰이는 **식별자** → 중복될 수 있는 값(이름·나이)은 쓰면 안 되고, 그런 조건은 쿼리로 분리
- **복수 경로 매개변수** `/users/{user_id}/items/{item_id}` : "누구의 → 무엇"을 URL 로 명확히 → 서버는 정확한 자원을 찾고, API 구조도 이해하기 쉬워짐
- 두 방법을 명확히 구분하면 복잡한 요청도 명료하게 처리 가능

```bash
curl http://127.0.0.1:8000/items/5                     # {"item_id":"5"}  ← 타입 힌트 없으면 문자열!
curl "http://127.0.0.1:8000/items/?skip=2&limit=5"     # & 가 있으면 따옴표로 감싸기
```

---

## 3. 타입 힌트 — FastAPI 의 검증 스위치

> **URL 로 들어온 값은 전부 문자열**이다. 타입 힌트를 붙이면 FastAPI 가 **형변환 + 검증**을 대신 해 준다

| 코드 | `/items/5` | `/items/abc` |
|---|---|---|
| `def read_item(item_id):` | `{"item_id": "5"}` (문자열) | `"abc"` 그대로 통과 |
| `def read_item(item_id: int):` | `{"item_id": 5}` (정수) | **422** (함수 실행 전 거절) |

- 타입 힌트의 역할: ① **요청 검증** ② 요청·응답이 **같은 타입**이 되도록 보장 ③ `/docs` 자동 문서 ④ IDE 자동 완성
- 기본값을 주면 선택 값: `data: str = "funcoding"`
- 고급 타입 (`typing`)

```python
@app.get("/items/")
def read_items(q: List[int] = Query([])):   # ?q=1&q=2&q=3 → [1,2,3]  (리스트 쿼리는 Query() 로 명시)
    return {"q": q}

@app.post("/create-item/")
def create_item(item: Dict[str, int]):      # 바디 {"apple": 5, "banana": 3}  (키 str, 값 int)
    return item
```

---

## 4. HTTP 메서드 — 같은 URL, 다른 행동 (CRUD)

| 메서드 | CRUD | 용도 | 데이터 위치 | 멱등성 |
|---|---|---|---|---|
| **GET** | Read | 조회 (read-only, 서버 상태 변경 X) | 경로·쿼리 | O (안전) |
| **POST** | Create | 새 리소스 생성 | **바디** | **X** (보낼 때마다 새로 생성) |
| **PUT** | Update | 리소스 **전체** 교체 (없으면 생성할 수도) | 경로 + 바디 | O |
| **PATCH** | Update | 리소스 **일부**만 수정 (전체 대체 X) | 경로 + 바디 | 보장 X |
| **DELETE** | Delete | 리소스 삭제 → 이후 접근 불가 | 경로 | O |

> ⚠️ 정정: GET 은 "멱등성을 지키지 않아도 되는" 게 아니라 오히려 **안전(Safe)하고 멱등**한 메서드. 멱등이 아닌 대표는 **POST**

| 메서드 | 경로 | 역할 |
|---|---|---|
| GET | `/items/{item_id}` | 하나 조회 |
| GET | `/items/` | 목록 조회 (쿼리) |
| POST | `/items/` | 생성 (바디) |
| PUT | `/items/{item_id}` | 수정 (경로 + 바디) |
| DELETE | `/items/{item_id}` | 삭제 |

- **Update 는 2-pass**: ① 그 데이터가 **있는지 확인**(없으면 404) → ② 수정한 데이터를 **저장**
- `/docs` 에서 색깔로 구분: GET 파랑 · POST 초록 · PUT 주황 · DELETE 빨강 → Try it out 으로 PUT·DELETE 도 테스트

```bash
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"name": "apple", "price": 1000}'
curl -X PUT  "http://127.0.0.1:8000/items/1" -H "Content-Type: application/json" -d '{"name": "apple", "price": 1200}'
curl -X DELETE "http://127.0.0.1:8000/items/5"
```

> 💡 Windows PowerShell 의 `curl` 은 다른 명령(Invoke-WebRequest)의 별칭 → **`curl.exe`** 를 쓰고 JSON 안 따옴표는 `\"` 로 이스케이프. 가장 쉬운 건 `/docs`
> ⚠️ 자료의 "5. 아이템 수정(PUT)" 예시는 `-X POST` 로 되어 있음 → 수정 테스트는 **`-X PUT` + `/items/{id}`** 로

---

## 5. Pydantic — 검증과 직렬화

> **FastAPI 에서 가장 중요한 부분 = 검증.** 검증하지 않으면 반도 못한 것

```
요청 JSON ──▶ [역직렬화 + 검증] ──▶ Item 객체 ──▶ 처리 ──▶ [직렬화] model_dump() ──▶ 응답 JSON
            타입·필수·제약 확인            (파이썬 객체)                dict → JSON
            실패하면 422 + detail(loc, msg)
```

| 개념 | 의미 |
|---|---|
| **데이터 검증** | 들어온 데이터가 올바른 형식·값인지 확인 (금액에 문자열 → 차단). `"25"` 같은 숫자 문자열은 25 로 자동 변환 |
| **직렬화** | 객체 → JSON/문자열. 서로 다른 시스템끼리 쉽게 주고받게 함 (반대 = 역직렬화) |

```python
class Item(BaseModel):                  # BaseModel 상속 = 요청 바디의 "테이블 정의"
    name: str                           # 기본값 없음 → 필수
    description: Optional[str] = None   # 기본값 있음 → 선택 (안 보내면 null)
    price: float
    tax: float = 0.1

@app.post("/items/")
def create_item(item: Item):            # 매개변수 타입이 BaseModel → "바디에서 받아라"
    return {"item": item.model_dump()}  # v2: model_dump()  (v1: dict())
```

**422 에러 읽는 법** — `loc` = 위치, `msg` = 이유

```json
{"detail": [{"type": "float_parsing", "loc": ["body", "price"], "msg": "Input should be a valid number..."}]}
```

---

## 6. Field() — 필드 제약 조건

| 옵션 | 의미 |
|---|---|
| `...` | 필수 (Ellipsis) |
| `default` | 기본값 → 선택 |
| `min_length` / `max_length` | 문자열 길이 |
| `gt` · `ge` · `lt` · `le` | 초과 · 이상 · 미만 · 이하 |
| `alias` | JSON 이름을 변수명과 다르게 (`tag` ↔ `"item-tags"`) |
| `title` · `description` | `/docs` 에 표시 |
| `pattern` | 정규식 (v1 `regex=` 는 에러) |

```python
name: str = Field(..., min_length=2, max_length=50)
price: float = Field(..., gt=0)
tag: List[str] = Field(default=[], alias="item-tags")
```

- 여러 제약을 동시에 어기면 `detail` 배열에 **에러가 모두** 담긴다
- ⚠️ `alias` 지정 후 `"tag"` 로 보내면 **에러 없이 무시**되고 기본값 `[]` 가 들어감

---

## 7. 중첩 모델 · List · Union · 제네릭

| 문법 | 의미 | 예 |
|---|---|---|
| 중첩 모델 | 모델을 다른 모델의 필드 타입으로 → 재사용·가독성·유지보수 | `image: Image` |
| `List[str]` | 리스트 + 안의 각 요소 타입까지 검사 | `["a", "b"]` |
| `Union[int, str]` | 여러 타입 중 하나 허용 | `3` 또는 `"Pro"` |
| `Generic[T]` | 타입 템플릿 — 구조는 같고 타입만 갈아 끼움 | `GenericItem[int]` |

- 3.10+ : `List[str]` → `list[str]`, `Union[int, str]` → `int | str`, `Optional[str]` → `str | None`
- `T = TypeVar('T')` : 왼쪽 `T` = 코드에서 쓰는 이름, 오른쪽 `'T'` = 타입 체커용 내부 이름 (관례상 같게)

---

## 8. 참고 — Jinja2 `{{ }}` 가 `<a>` 에서 안 보였던 이유

- `{{ }}` (머스태시) 는 **정상 작동**했다. Jinja2 는 HTML 을 모르고 **글자만 치환**
- `<a {{ task1 }}></a>` → `<a 할 일 1></a>` : 값이 **속성 자리**에 들어가서 화면에 안 보인 것
- 화면에 보일 글자는 **태그 사이**에: `<li><a href="/about">{{ task1 }}</a></li>`
- 확인: `Ctrl + U`(페이지 소스)에서는 값이 들어가 있음

---

## ✅ 확인 질문

| 질문 | 답 |
|---|---|
| 경로 매개변수에 이름·나이를 쓰면 안 되는 이유? | 중복 가능 → 한 주소가 여러 자원을 가리킴. 식별자는 **고유값**, 조건은 쿼리로 |
| `def f(item_id)` 로 `/items/5` 를 받으면? | `"5"` (문자열). `item_id: int` 여야 5 (정수) |
| `/items/` 와 `/items/{item_id}` 의 차이? | 값 없이 호출하면 쿼리 매개변수 쪽(`/items/`)이 실행됨 |
| POST 를 두 번 보내면? | 리소스가 2개 생성 → **멱등 X** |
| PUT 과 PATCH 차이? | PUT 전체 교체 / PATCH 일부 수정 |
| 422 와 404 의 차이? | 422 = 형식·값 검증 실패(함수 실행 전) / 404 = 형식은 맞지만 그 자원이 없음 |
| `Field(...)` 의 `...` 는? | 필수 필드 |

---

## 🧭 전체 흐름 한눈에 보기

> 오늘 배운 라우팅 → 매개변수 → 타입 힌트 → CRUD → Pydantic 을 `main.py` 하나로 (메모리 dict 를 DB 대신 사용, 전 엔드포인트 실행 확인 완료)

```python
# =====================================================================
# 오늘 배운 전체 흐름: 라우팅 → 경로/쿼리 매개변수 → 타입 힌트 → HTTP 메서드(CRUD) → Pydantic 검증
#   실행 : uvicorn main:app --reload
#   확인 : http://127.0.0.1:8000/docs  (Swagger UI → Try it out)
#   필요 : pip install fastapi uvicorn
# =====================================================================
from typing import Generic, List, Optional, TypeVar, Union

from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel, Field

app = FastAPI()  # 라우팅 표(URL ↔ 함수)를 들고 있는 "안내 데스크"


# ---------------------------------------------------------------------
# [1] 라우팅 — 데코레이터 = "이 메서드 + 이 URL 요청은 아래 함수가 담당"
# ---------------------------------------------------------------------
@app.get("/")                                   # GET / 요청 → read_root 실행
def read_root():
    return {"message": "Hello, FastAPI"}        # dict 를 return 하면 FastAPI 가 자동으로 JSON 응답


# ---------------------------------------------------------------------
# [2] 경로 매개변수 vs 쿼리 매개변수 (+ 타입 힌트)
#   URL 로 들어온 값은 원래 전부 '문자열'
#   → 타입 힌트가 없으면  /raw/5 → {"item_id": "5"}  (문자열 그대로)
#   → 타입 힌트(int)가 있으면 FastAPI 가 형변환 + 검증, /items/abc → 422 (함수 실행 전에 거절)
# ---------------------------------------------------------------------
@app.get("/raw/{item_id}")
def read_raw(item_id):                          # 타입 힌트 없음 → "5"
    return {"item_id": item_id}


@app.get("/items/{item_id}")                    # {item_id} = 경로 매개변수: 특정 자원 '하나'를 식별 → 고유값(PK) 사용, 필수
def read_item(item_id: int):                    # 함수 매개변수 이름 = 중괄호 안 이름 (반드시 일치)
    if item_id not in fake_db:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item_id": item_id, "item": fake_db[item_id]}


@app.get("/items/")                             # 경로에 없는 매개변수 = 쿼리 매개변수 (?skip=0&limit=10)
def read_items(skip: int = 0, limit: int = 10): # 기본값이 있으면 생략 가능(선택) → 필터·정렬·페이지네이션용
    items = list(fake_db.items())[skip: skip + limit]
    return {"skip": skip, "limit": limit, "items": dict(items)}


@app.get("/multi/")                             # List 를 쿼리로 받기: ?q=1&q=2&q=3 → [1, 2, 3]
def read_multi(q: List[int] = Query([])):       # 리스트 쿼리는 Query() 로 "쿼리에서 여러 개 받는 값"임을 명시
    return {"q": q}


# 복수 경로 매개변수: /users/1/items/3 처럼 계층(누구의 → 무엇)을 URL 로 명확히 표현
@app.get("/users/{user_id}/items/{item_id}")
def read_user_item(user_id: int, item_id: int):
    return {"user_id": user_id, "item_id": item_id}


# ---------------------------------------------------------------------
# [3] Pydantic 모델 — 요청 바디(JSON)의 "모양"을 정의 → 자동 검증 · 형변환 · /docs 문서화
# ---------------------------------------------------------------------
class Image(BaseModel):                         # 중첩 모델: 다른 모델의 필드 타입으로 재사용
    url: str
    name: str


class Item(BaseModel):
    # Field(...) : ... = 필수,  min_length/max_length = 문자열 길이 제약
    name: str = Field(..., min_length=2, max_length=50)
    # Optional + 기본값 None = 선택 필드 (안 보내면 null)
    description: Optional[str] = Field(None, max_length=300)
    # gt=0 : 0 '초과'만 허용 (ge 이상, lt 미만, le 이하)
    price: float = Field(..., gt=0)
    # alias : JSON 에서는 "item-tags" 로 주고받음 ("tag" 로 보내면 에러 없이 무시되고 [] 가 들어감!)
    tag: List[str] = Field(default=[], alias="item-tags")
    # Union : 정수 또는 문자열 허용 (3.10+ 에서는 int | str)
    variant: Union[int, str, None] = None
    image: Optional[Image] = None               # 중첩: {"image": {"url": ..., "name": ...}}


fake_db: dict[int, dict] = {}                   # 연습용 메모리 DB (서버 재시작하면 사라짐)


# ---------------------------------------------------------------------
# [4] HTTP 메서드 = 같은 URL 이라도 "무엇을 할지"를 메서드로 구분 (RESTful)
#   POST 생성(멱등 X) · GET 조회(안전·멱등) · PUT 전체 교체(멱등) · PATCH 일부 수정 · DELETE 삭제(멱등)
# ---------------------------------------------------------------------
@app.post("/items/")                            # Create — 데이터는 '요청 바디'에 담겨 옴
def create_item(item: Item):                    # 매개변수 타입이 BaseModel → 바디 JSON 으로 인식 & 검증 (실패 시 422)
    new_id = max(fake_db, default=0) + 1        # 가장 큰 id + 1 (삭제 후에도 겹치지 않게)
    fake_db[new_id] = item.model_dump()         # 직렬화: 모델 객체 → dict (v1 은 .dict())
    return {"id": new_id, "item": fake_db[new_id]}


@app.put("/items/{item_id}")                    # Update — "2-pass": ① 있는지 확인 → ② 새 데이터로 저장
def update_item(item_id: int, item: Item):      # 경로(어떤 것) + 바디(무엇으로) 를 동시에 받음
    if item_id not in fake_db:                  # ① 존재 확인 → 없으면 404
        raise HTTPException(status_code=404, detail="Item not found")
    fake_db[item_id] = item.model_dump()        # ② 전체 교체 (PUT = 통째로 바꿈)
    return {"item_id": item_id, "updated_item": fake_db[item_id]}


@app.delete("/items/{item_id}")                 # Delete — 삭제 후엔 다시 조회해도 404
def delete_item(item_id: int):
    if fake_db.pop(item_id, None) is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"message": f"Item {item_id} has been deleted"}


# ---------------------------------------------------------------------
# [5] 제네릭 모델 — 타입 템플릿: 같은 구조에 content 타입만 바꿔 끼움
# ---------------------------------------------------------------------
T = TypeVar("T")                                # 왼쪽 T = 코드에서 쓰는 이름, 오른쪽 'T' = 타입 체커용 내부 이름


class GenericItem(BaseModel, Generic[T]):
    name: str
    content: T                                  # 사용 시점에 타입 결정


@app.post("/generic_items/")
def create_generic(item: GenericItem[int]):     # content 는 정수만 → "hello" 면 422
    return {"item": item.model_dump()}


@app.post("/generic_str/")
def create_generic_str(item: GenericItem[str]): # 같은 모델, content 는 문자열
    return {"item": item.model_dump()}
```

```bash
# 테스트 순서 (서버는 다른 터미널에서 실행 중)
curl http://127.0.0.1:8000/raw/5                     # {"item_id":"5"}        ← 문자열
curl http://127.0.0.1:8000/items/abc                 # 422                    ← 타입 힌트 검증
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json"      -d '{"name": "Bread", "price": 3.5, "item-tags": ["food"], "image": {"url": "http://a.com/b.jpg", "name": "front"}}'
curl http://127.0.0.1:8000/items/1                   # 조회
curl "http://127.0.0.1:8000/items/?skip=0&limit=5"   # 목록
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"name": "A", "price": -1}'   # 422 에러 2개
curl -X PUT "http://127.0.0.1:8000/items/1" -H "Content-Type: application/json" -d '{"name": "Bread2", "price": 4}'
curl -X DELETE "http://127.0.0.1:8000/items/1"       # 다시 GET 하면 404
```
