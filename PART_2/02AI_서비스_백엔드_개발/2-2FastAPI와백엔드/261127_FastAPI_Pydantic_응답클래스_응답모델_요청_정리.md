# 261127 FastAPI — Pydantic · 응답 모델 · 응답 클래스 · 요청 정리

## 📌 오늘의 키워드

| 키워드 | 한 줄 정의 |
|---|---|
| **Protocol** | 불특정 다수와 통신하기 위해 정해둔 "보내는 법 / 받는 법"의 약속 |
| **데이터 검증 (Validation)** | 들어온 데이터가 올바른 형식·값인지 확인 → 서버는 철저히 검증해야 함 |
| **직렬화 (Serialization)** | 객체 → 문자열/바이트(JSON 등)로 변환. 반대는 역직렬화 |
| **`Field()`** | Pydantic 필드에 제약 조건(길이, 범위, 별칭 등) 지정 |
| **중첩 모델** | 모델 안에 다른 모델을 필드 타입으로 사용 |
| **`List` / `Union` / Generic** | 리스트 타입 / 여러 타입 중 하나 / 타입 템플릿(`TypeVar`, `Generic[T]`) |
| **`response_model`** | 응답 데이터의 **구조** (어떤 필드가 들어가나) |
| **`response_class`** | 응답 데이터의 **형식** (JSON / HTML / Text / Redirect) |
| **Redirect** | 클라이언트를 다른 URL로 이동시킴 (307 + `location` 헤더) |
| **`Query()` / `Body()`** | 쿼리 매개변수 / 요청 바디를 받고 검증 규칙 지정 |
| **422 vs 500** | 요청 검증 실패(클라이언트 잘못) vs 응답 검증 실패(서버 잘못) |
| **Interface** | 서로 다른 두 시스템이 데이터를 주고받기 위해 미리 약속한 규칙(형식) |
| **SPA / MSA** | 한 페이지에서 데이터만 교체하는 웹 방식 / 서비스를 작은 단위로 쪼갠 아키텍처 |

---

## 0. 왜 이런 과정이 필요한가?

- 웹 통신은 **네트워크 안에서 불특정 다수**와 데이터를 주고받는다.
- 그래서 **명확하게 받는 방법과 보내는 방법(Protocol)** 이 정해져 있어야 한다.
- 오늘 배운 흐름

```
요청(Request) 데이터 구조 정의 (Pydantic)
   → 서버가 요청을 검증하고 처리
   → 응답 모델(response_model)로 응답의 "구조"를 정하고
   → 응답 클래스(response_class)로 응답의 "형식"을 정해서 돌려준다
```

### Request / Response 비유 (여행 도장)

- 클라이언트가 서버로 **여행**을 간다. 사용자 접속 단위는 **스레드**로 관리된다.
- 서버는 도장 2개를 준다.
  - **Request 도장**: 사용자 정보(세션, ID 등)를 담는다 → 사용자끼리 독립적으로 구분 가능
  - **Response 도장**: 서버를 돌아다니며 기념품(응답 정보)을 모아 돌아온다
- 즉, 서버는 **요청 1개마다 Request–Response를 페어링**해서 만든다.

---

## 1. Pydantic — `Field()`로 필드 제약 조건

| 옵션 | 설명 |
|---|---|
| `...` | 필수 필드 (Ellipsis) |
| `default` | 기본값 → 있으면 선택 필드 |
| `alias` | JSON 이름을 파이썬 변수명과 다르게 |
| `title`, `description` | `/docs` 문서에 표시 |
| `min_length` / `max_length` | 문자열 길이 |
| `gt`, `ge`, `lt`, `le` | 초과, 이상, 미만, 이하 |
| `pattern` | 정규식 (v1의 `regex`는 에러) |

```python
from pydantic import BaseModel, Field
from typing import List, Optional

class Item(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)                # 필수, 2~50자
    description: Optional[str] = Field(None, max_length=300)          # 선택
    price: float = Field(..., gt=0)                                    # 필수, 0 초과
    tag: List[str] = Field(default=[], alias="item-tags")              # 선택, 기본값 빈 리스트
```

- 검증 실패 → **422 Unprocessable Entity**, `detail` 배열에 `loc`(위치)와 `msg`(이유)
- 여러 조건을 동시에 위반하면 에러가 **모두** 배열에 담긴다.
- ⚠️ `alias` 지정 시 `"tag"`로 보내면 **에러 없이 무시**되고 기본값이 들어감 → `"item-tags"`로 보내야 함

## 2. 중첩 모델

```python
class Image(BaseModel):
    url: str
    name: str

class Item(BaseModel):
    name: str
    image: Image          # 다른 모델을 타입으로 사용
```

- 장점: **재사용성 · 가독성 · 유지보수**
- 이미지·영상은 보통 **URL**로 가져오고, 업로드할 때는 **직렬화해서 byte 형태**로 서버에 보낸다.

## 3. List / Union / Generic

```python
from typing import List, Union, TypeVar, Generic

class Item(BaseModel):
    tags: List[str]               # 리스트 안 각 항목 타입까지 검사
    variant: Union[int, str]      # 정수 또는 문자열

T = TypeVar('T')                  # 타입 변수 (자리 표시자)
class GenericItem(BaseModel, Generic[T]):
    name: str
    content: T                    # 사용 시점에 타입 결정 → GenericItem[int]
```

- Python 3.10+: `list[str]`, `int | str` 로도 작성 가능
- 직렬화: v2는 `model_dump()` (v1은 `dict()`)

---

## 4. 응답 모델 (`response_model`) — 응답의 "구조"

- 반환 데이터를 **검증 → 필터링 → 직렬화 → 문서화**
- **모델에 없는 필드는 자동 제거** → 비밀번호, 원가, 내부 ID 숨기기(보안)

```python
class Item(BaseModel):
    name: str
    price: float

@app.get("/items/{item_id}", response_model=Item)
def read_item(item_id: int):
    return {"name": "Simple Item", "price": 50.0, "dis_price": 45.0}
# → {"name": "Simple Item", "price": 50.0}   (dis_price 사라짐)
```

| 종류 | 지정 방법 |
|---|---|
| 기본 | `response_model=Item` |
| Generic | `response_model=GenericItem[str]` (실무: `{"success":..., "data":...}` 통일) |
| Union | `response_model=Union[Cat, Dog]` |
| List | `response_model=List[Item]` |

- ⚠️ 반환 데이터에 필수 필드가 빠지면 **500** (서버 코드 잘못)

## 5. 응답 클래스 (`response_class`) — 응답의 "형식"

| 클래스 | 용도 | Content-Type |
|---|---|---|
| `JSONResponse` (기본) | dict·모델을 JSON으로 | `application/json` |
| `HTMLResponse` | 웹페이지 | `text/html` |
| `PlainTextResponse` | 로그, health check | `text/plain` |
| `RedirectResponse` | 다른 URL로 이동 | 본문 없음, `location` 헤더 |

```python
from fastapi.responses import HTMLResponse, RedirectResponse

@app.get("/html", response_class=HTMLResponse)
def read_html():
    return "<h1>This is HTML</h1>"

@app.get("/redirect")
def read_redirect():
    return RedirectResponse(url="/text")   # 307 + location: /text
```

- **응답 모델 vs 응답 클래스**
  - 모델 = **어떤 구조**인가 (필드)
  - 클래스 = **템플릿**, 형식을 지정 (JSON? HTML? 텍스트?)
  - FastAPI는 응답 모델 객체를 `JSONResponse` 클래스로 **JSONResponse 객체로 변환해서 반환**한다.
- `response_class` 없이 HTML 문자열을 반환하면 → JSON 문자열(`"<h1>..."`)로 나가서 태그가 글자 그대로 보임
- 상태 코드 직접 지정: `return JSONResponse(content={...}, status_code=201)`
- 리다이렉트 예: 로그인 후 메인으로, 글 작성 후 목록으로
- `curl -i` 로 헤더 확인, `curl -L` 로 리다이렉트 따라가기 (PowerShell은 `curl.exe`)

---

## 6. 요청 — `Query()` / `Body()`

**요청(Request)**: 클라이언트가 서버에서 정보를 얻거나 서버로 정보를 전달하기 위해 보내는 HTTP 메시지
→ 구성: **Method / URL / Headers / Body**

| 구분 | 쿼리 매개변수 | 요청 바디 |
|---|---|---|
| 위치 | URL `?키=값` | HTTP 본문 (JSON) |
| 함수 | `Query()` | `Body()` 또는 Pydantic 모델 |
| 메서드 | GET | POST, PUT, PATCH |
| 필수 / 선택 | `Query(...)` / `Query(None)` | `Body(...)` / `Body(None)` |
| 에러 `loc` | `["query", ...]` | `["body", ...]` |

```python
from fastapi import Query, Body

@app.get("/products/")
def read_products(page: int = Query(1, ge=1, le=100),
                  search: Optional[str] = Query(None, alias="q", max_length=50)):
    return {"page": page, "search": search}

@app.post("/items/")
def create_item(item: dict = Body(...)):
    return {"item": item}
```

- Query 옵션: `min_length`, `max_length`, `alias`, `deprecated`(문서 표시만), `description`, `ge`, `le`, `pattern`
- **GET에는 Body가 필요 없다** → 에러 메시지에도 body 관련 내용이 나오지 않는다.
- `dict`로 받으면 필드 검증이 안 됨 → 실무는 **Pydantic 모델**
- 최신 버전: `regex` → `pattern`, `example` → `examples`

---

## 7. 백엔드 개발 & 실습 목표

- **인터페이스**: 서로 다른 두 시스템이나 코드가 데이터를 주고받기 위해 **미리 약속된 규칙(형식)**
  → Pydantic 모델(요청/응답 모델)이 바로 그 약속

**실습 학습 목표 (회원 관리 CRUD)**

1. SQLAlchemy 없이 **PyMySQL**로 MySQL에 연결하고 SQL 직접 실행
2. 회원가입 / 조회 / 비밀번호 수정 / 탈퇴 (**CRUD**)를 API + HTML 화면으로 구현
3. 휴대폰 번호는 **정규표현식**으로 검증, 비밀번호는 **bcrypt 해시**로 저장
4. **Postman**으로 API 테스트 후 MySQL에서 데이터 변화 확인
5. 한 파일(v1) → **실무형 폴더 구조(v2)** 로 분리

---

## 8. 참고 — SPA / MSA / 프로젝트 발표

- **SPA (Single Page Application)**: 최초에 HTML 한 번만 로드 → 이후 **JSON 데이터만** 받아 화면 일부를 교체
  - 장점: 깜빡임 없음, 앱처럼 부드러운 UX / 기술: React, Vue, Angular
  - 반대: **MPA** — 이동할 때마다 새 HTML을 통째로 받음
  - 👉 앞으로 프로젝트는 **SPA로 구현**
- **MSA (Microservices Architecture)**: 큰 앱을 작고 독립적인 서비스로 쪼개 개발·배포·운영
- **발표 구성**: 프로젝트 개요 → 주요 기능 → **트러블 슈팅** → 시연 → 향후 계획
  - 개요: 선정 이유, 필요성, 서비스 구조, 시스템 아키텍처
  - 트러블 슈팅에서 **어떻게 해결했는가**가 중요 (예: 동시성 제어, 속도 개선)
  - 기획: **문제 정의**가 핵심 → 그 전에 수요·니즈·필요성 확인

---

## 🔁 오늘 배운 전체 흐름 한눈에 보기

```python
# main.py
# 실행: uvicorn main:app --reload
# 테스트: http://127.0.0.1:8000/docs (Swagger UI) 또는 Postman / curl

from typing import List, Optional, Union, TypeVar, Generic

from fastapi import FastAPI, Query, Body
from fastapi.responses import HTMLResponse, PlainTextResponse, RedirectResponse, JSONResponse
from pydantic import BaseModel, Field

app = FastAPI()

# =====================================================================
# [1] Pydantic 모델 = 클라이언트와 서버 사이의 "약속(인터페이스)"
#     서버는 불특정 다수의 데이터를 받으므로 철저히 검증해야 한다.
# =====================================================================

# --- 중첩될 모델: 재사용성 / 가독성 / 유지보수 ---
class Image(BaseModel):
    url: str          # 이미지는 파일 자체가 아니라 URL로 주고받는다
    name: str

# --- 요청(입력) 모델: Field()로 상세 제약 조건 ---
class ItemIn(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)          # ... = 필수, 2~50자
    description: Optional[str] = Field(None, max_length=300)     # 기본값 None = 선택
    price: float = Field(..., gt=0)                              # 0 초과 (gt=greater than)
    cost: float = Field(..., ge=0)                               # 원가(내부 정보) - 응답에서 숨길 예정
    tag: List[str] = Field(default=[], alias="item-tags")        # JSON에서는 "item-tags"로 보내야 함
    variant: Union[int, str] = 1                                 # 정수 또는 문자열 허용
    image: Optional[Image] = None                                # 중첩 모델

# --- 응답(출력) 모델: 클라이언트에게 보여줄 필드만 정의 ---
class ItemOut(BaseModel):
    name: str
    price: float
    tag: List[str] = []
    # cost 가 없음 → response_model 로 지정하면 자동으로 걸러진다 (보안)

# --- 제네릭 응답 모델: 모든 응답을 같은 형식 {"success", "data"} 로 통일 ---
T = TypeVar("T")                       # 타입 변수 (자리 표시자)

class ApiResponse(BaseModel, Generic[T]):
    success: bool = True
    data: T                            # 실제 타입은 ApiResponse[ItemOut] 처럼 사용 시점에 결정

# 가짜 DB
fake_db: List[dict] = []

# =====================================================================
# [2] 요청 - 요청 바디(Body): POST로 데이터 생성
#     요청 JSON → ItemIn 검증(실패 시 422) → 처리 → 응답 모델로 필터링
# =====================================================================
@app.post("/items/", response_model=ApiResponse[ItemOut])
def create_item(item: ItemIn):
    data = item.model_dump()           # 직렬화: 모델 객체 → dict (v1은 dict())
    fake_db.append(data)               # cost 까지 DB에는 저장
    return {"data": data}              # 응답에서는 ItemOut 필드만 남음 (cost 제거)

# --- dict + Body(): 필드 검증이 안 되므로 실무에서는 Pydantic 모델 권장 ---
@app.post("/feedback/")
def feedback(body: Optional[dict] = Body(None)):   # Body(None) = 선택, Body(...) = 필수
    return {"received": body}

# =====================================================================
# [3] 요청 - 쿼리 매개변수(Query): GET으로 조회 (GET에는 Body 없음!)
# =====================================================================
@app.get("/items/", response_model=List[ItemOut])   # List 응답 모델
def read_items(
    keyword: Optional[str] = Query(None, alias="q", max_length=20,
                                   description="검색어"),   # URL에서는 ?q=... 로 보냄
    page: int = Query(1, ge=1, le=100),                     # 1 이상 100 이하, 기본값 1
):
    items = fake_db
    if keyword:
        items = [i for i in items if keyword in i["name"]]
    return items                       # 각 항목이 ItemOut 구조로 필터링 (cost 제거)

# =====================================================================
# [4] 응답 클래스(response_class) = 응답의 "형식"
#     (응답 모델 = 구조, 응답 클래스 = 형식/템플릿)
# =====================================================================

# JSON (기본값) - 상태 코드를 직접 지정하고 싶으면 객체를 직접 반환
@app.get("/json")
def read_json():
    return JSONResponse(content={"msg": "created"}, status_code=201)

# HTML - response_class 가 없으면 "<h1>..." JSON 문자열로 나가서 태그가 그대로 보임
@app.get("/html", response_class=HTMLResponse)
def read_html():
    return "<h1>상품 목록 페이지</h1>"

# PlainText - 따옴표 없는 순수 텍스트 (health check, 로그)
@app.get("/health", response_class=PlainTextResponse)
def health():
    return "OK"

# Redirect - 본문 없이 307 + location 헤더 → 클라이언트가 그 주소로 다시 요청
@app.get("/old-html")
def old_html():
    return RedirectResponse(url="/html")

# =====================================================================
# 요약 흐름
#  클라이언트 요청(Method/URL/Headers/Body)
#   → Query()/Body()/Pydantic 모델로 요청 검증   (실패: 422, 클라이언트 잘못)
#   → 서버 로직 처리 (DB 등)
#   → response_model 로 응답 구조 검증·필터링     (실패: 500, 서버 잘못)
#   → response_class 로 응답 형식 결정 (JSON/HTML/Text/Redirect)
#   → 클라이언트에게 응답(Response)
# =====================================================================
```
