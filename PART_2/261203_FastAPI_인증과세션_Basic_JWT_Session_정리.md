# 인증과 세션 — Basic · JWT · Session 정리

## 학습 목표
- 인증(Authentication)의 의미와 HTTP `Authorization` 헤더의 역할을 설명할 수 있다.
- FastAPI의 `HTTPBasic` + `Depends`로 Basic 인증을 구현할 수 있다.
- JWT 구조(Header.Payload.Signature)를 이해하고 PyJWT로 토큰을 발급·검증할 수 있다.
- `SessionMiddleware`로 세션을 사용하고, 세션과 JWT의 차이를 설명할 수 있다.

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 요약 |
|---|---|
| 인증 (Authentication) | **"누구세요?"** — 요청 보낸 사용자가 누구인지 확인 (로그인) |
| 인가 (Authorization) | **"이거 해도 돼요?"** — 권한 확인 (관리자만 삭제 가능) |
| `Authorization` 헤더 | 인증 정보를 담아 보내는 HTTP 요청 헤더 (`Basic …` / `Bearer …`) |
| `WWW-Authenticate` 헤더 | 서버가 401 응답에 실어 "이 방식으로 인증해라"라고 알려주는 헤더 |
| Base64 | 바이너리 → 64개 안전한 문자로 바꾸는 **인코딩**. 암호화 ❌, 누구나 복원 가능 |
| 해시 (SHA-256) | 되돌릴 수 없는 변환. 같은 입력 = 항상 같은 출력 |
| bcrypt | 비밀번호 저장용 해시. 랜덤 salt + 일부러 느림(cost) → 매번 결과가 다름 |
| `secrets.compare_digest` | 항상 같은 시간이 걸리는 비교 → **타이밍 공격** 방지 |
| `HTTPBasic` / `HTTPBasicCredentials` | 헤더에서 아이디·비번 꺼내는 검문소 / 꺼낸 값을 담는 상자(`.username`, `.password`) |
| `Depends` · 의존성 체인 | 엔드포인트 실행 **전에** 인증 함수가 먼저 실행됨 |
| JWT | 사용자 정보(클레임)를 담고 **서명**한 토큰 문자열. 서버는 상태 저장 X |
| 클레임 (claim) | Payload 안의 데이터 (`sub`, `exp`, `iat`, `role` …) |
| HS256 (HMAC-SHA256) | 비밀키 1개로 서명·검증하는 대칭키 방식 |
| `OAuth2PasswordBearer` | `Authorization: Bearer <토큰>`에서 토큰 문자열만 꺼내줌 (검증은 X) |
| `OAuth2PasswordRequestForm` | `/token` 로그인용 form(username, password) 파싱 |
| 401 vs 403 | 401 = 누구인지 모름(다시 로그인) / 403 = 누군지 알지만 권한 없음 |
| Access / Refresh Token | 짧은 출입증(15분~1시간) / 재발급용 긴 교환권(1~2주) |
| 세션 · `SessionMiddleware` | 쿠키로 "같은 사용자"임을 기억. Starlette는 **서명된 쿠키 세션** |
| `SECRET_KEY` | 서명의 핵심. 32바이트 이상, 코드에 직접 쓰지 말고 환경변수로 |

---

## 1. 인증의 기초 — 무엇이 비밀인가

### 세 가지 변환 비교

| 변환 | 되돌릴 수 있나 | 특징 | 어디에 쓰나 |
|---|---|---|---|
| **Base64** | ✅ 누구나 | 단순 인코딩, 크기 약 33% 증가 | Basic 헤더, JWT Header/Payload, 세션 쿠키 |
| **SHA-256** | ❌ | 같은 입력 → 같은 출력 (미리 계산한 표로 역추적 위험) | 데이터 무결성 확인 |
| **bcrypt** | ❌ | 랜덤 salt + cost(2¹²회 반복) → 같은 비번도 매번 다른 해시 | **비밀번호 저장** |

```python
# bcrypt 해시 = $2b$ (알고리즘) 12$ (cost) + salt 22자 + 해시 31자 → 총 60자
hashed = bcrypt.hashpw(plain.encode(), bcrypt.gensalt()).decode()
bcrypt.checkpw(plain.encode(), hashed.encode())   # 저장된 salt로 다시 계산해서 비교
```

### 왜 `==` 대신 `compare_digest`?
- `==`는 앞 글자부터 비교하다 **다르면 즉시 멈춤** → 많이 맞을수록 오래 걸림
- 공격자가 응답 시간 차이로 한 글자씩 맞혀가는 **타이밍 공격** 가능
- `secrets.compare_digest(a, b)` → 결과와 상관없이 **항상 끝까지** 비교

> 💡 `random`은 예측 가능한 유사 난수 → 보안용 랜덤 값은 `secrets.token_hex()`, `secrets.token_urlsafe()` 사용

---

## 2. HTTP Basic 인증

매 요청마다 `Authorization: Basic base64(아이디:비밀번호)`를 보내는 가장 단순한 방식.

```
Authorization: Basic YWxpY2U6cGFzc3dvcmQ=
                └방식┘ └─ "alice:password"를 Base64로 인코딩
```

> ⚠️ Base64는 암호화가 아님 → **반드시 HTTPS**와 함께. 주로 내부 관리자 API, 테스트 서버, Swagger 접근 제한 등에 사용.

### 핵심 코드 (02_basic_auth)
```python
security = HTTPBasic()   # 서버 켜질 때 '검문소'를 미리 하나 만들어 둠

def get_current_username(credentials: HTTPBasicCredentials = Depends(security)) -> str:
    saved = USERS.get(credentials.username)
    # 없는 아이디여도 비교를 한 번 수행 → 응답 시간으로 아이디 존재 여부가 드러나지 않게
    ok = secrets.compare_digest(credentials.password.encode(), (saved or "x" * 16).encode())
    if saved is None or not ok:
        raise HTTPException(401, "Unauthorized", headers={"WWW-Authenticate": "Basic"})
    return credentials.username

@app.get("/users/me")
def read_current_user(username: str = Depends(get_current_username)):
    return {"username": username}
```

### 의존성 체인
```
Authorization 헤더 → security(HTTPBasic) → get_current_username → read_current_user
                     헤더 → credentials      credentials → 'alice'   username → 응답
```
- `security`가 **실행된 결과물 자체**가 `HTTPBasicCredentials` 객체로 `credentials`에 들어옴
- 로그인이 필요한 API에 `Depends(get_current_username)`만 붙이면 같은 검사 적용

### 응답 정리
| 요청 | 결과 | 누가 응답? |
|---|---|---|
| 헤더 없음 | 401 `Not authenticated` + `WWW-Authenticate: Basic` | `HTTPBasic` (우리 함수 실행 X) |
| 비밀번호 틀림 | 401 `Unauthorized` | 우리 함수 (`HTTPException`) |
| 정상 | 200 `{"username": "alice"}` | 엔드포인트 |

> 💡 `WWW-Authenticate: Basic`을 넣어야 비밀번호가 틀렸을 때 브라우저가 **로그인 창을 다시** 띄움

---

## 3. JWT 구조와 검증

### 구조: `Header.Payload.Signature`
| 부분 | 내용 | 디코딩 예 |
|---|---|---|
| ① Header | 토큰 타입 · 알고리즘 | `{"alg":"HS256","typ":"JWT"}` |
| ② Payload | 클레임(데이터) — **누구나 읽을 수 있음** | `{"sub":"alice","role":"user","iat":…,"exp":…}` |
| ③ Signature | `HMAC-SHA256(①.②, SECRET_KEY)` | 비밀키 없이는 만들 수 없음 |

- **장점**: 상태 없음(서버 저장 X) · 분산 시스템(같은 키만 있으면 각 서버가 검증) · 확장성(별도 저장소 **불필요**)
- **단점**: Payload 노출 → 비밀번호·개인정보 금지 / `exp` 없으면 영원히 유효 / 발급 후 강제 무효화 어려움

### 주요 클레임
| 클레임 | 의미 |
|---|---|
| `sub` | 주체(사용자 ID) — **반드시 문자열** (PyJWT 2.10+ 숫자면 `InvalidSubjectError`) |
| `exp` | 만료 시간 |
| `iat` | 발급 시간 |
| `nbf` | 이 시간 이전엔 사용 불가 |
| 사용자 정의 | `"role": "admin"` 등 |

### 발급 · 검증 코드 (03_jwt_basics)
```python
def create_token(data: dict, expires_delta=timedelta(minutes=30)) -> str:
    payload = data.copy()                       # 원본 dict 변경 방지
    now = datetime.now(timezone.utc)            # utcnow() 대신
    payload.update({"iat": now, "exp": now + expires_delta})
    return jwt.encode(payload, SECRET_KEY, algorithm="HS256")

def check_token(token: str) -> str:
    try:
        jwt.decode(token, SECRET_KEY, algorithms=["HS256"])   # algorithms 빠지면 DecodeError
        return "valid"
    except ExpiredSignatureError:     # ← 하위 예외를 먼저!
        return "expired"
    except InvalidTokenError:
        return "invalid"
```

### 위조가 거부되는 이유
- payload의 `role`을 `admin`으로 바꿔도 서명은 그대로
- 서버가 바뀐 `①.②`로 서명을 **다시 계산** → 붙어온 서명과 다름 → `InvalidSignatureError`
- 다른 키로 서명한 토큰도 같은 이유로 invalid

### 예외 계층 (except 순서가 중요한 이유)
```
PyJWTError
 └ InvalidTokenError                ← 모든 검증 실패의 부모
    ├ ExpiredSignatureError         (exp 지남)
    ├ DecodeError
    │   └ InvalidSignatureError     (서명 불일치)
    ├ ImmatureSignatureError        (nbf/iat가 미래)
    ├ InvalidSubjectError           (sub가 문자열 아님)
    └ MissingRequiredClaimError
```
> 부모(`InvalidTokenError`)를 먼저 잡으면 만료도 전부 "invalid"가 됨 → 클라이언트가 "다시 로그인해야 하는지" 알 수 없음

### 알고리즘
| 종류 | 알고리즘 | 키 |
|---|---|---|
| HMAC (대칭키) | HS256/384/512 | 비밀키 1개로 서명·검증 — 발급·검증 서버가 같을 때 |
| RSA (비대칭키) | RS256 … | 개인키로 서명, 공개키로 검증 — 외부 서버가 함께 검증할 때 |
| ECDSA | ES256 … | RSA보다 짧은 키 |

---

## 4. JWT 로그인 API (OAuth2 Bearer 표준)

```
① POST /token (form: username, password)
   → USERS_DB 조회 + bcrypt.checkpw
   → {"access_token": "eyJ…", "token_type": "bearer"}
② 이후 요청: Authorization: Bearer eyJ…
   → oauth2_scheme(토큰만 꺼냄) → get_current_user(검증+DB 조회) → 엔드포인트
```

### 핵심 코드 (04_jwt_api)
```python
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")   # Swagger [Authorize] 버튼이 /token 호출

def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except ExpiredSignatureError:
        raise credentials_error("Token has expired")
    except InvalidTokenError:
        raise credentials_error("Invalid token")
    user = USERS_DB.get(payload.get("sub"))   # payload의 role만 믿지 않고 DB 재조회
    if user is None:
        raise credentials_error("User not found")
    return user

def require_admin(user: dict = Depends(get_current_user)) -> dict:   # 의존성이 의존성을 사용
    if user["role"] != "admin":
        raise HTTPException(403, "Admin only")
    return user
```

### 상태 코드 결정 순서
| 순서 | 검사 | 실패 시 |
|---|---|---|
| 1 | Authorization 헤더 있나? | 401 Not authenticated (`oauth2_scheme`이 응답) |
| 2 | 서명·형식 올바른가? | 401 Invalid token |
| 3 | 만료되지 않았나? | 401 Token has expired |
| 4 | `sub` 사용자가 DB에 있나? | 401 User not found |
| 5 | (/admin) role == admin? | **403** Admin only |
| — | 모두 통과 | 200 OK |

> 💡 로그인 실패 시 "아이디가 틀렸는지 비번이 틀렸는지" 구분하지 않음 → 아이디 존재 여부 노출 방지
> 💡 DB 재조회 이유: 토큰 발급 후 권한 변경·계정 삭제가 있을 수 있기 때문

### Access Token + Refresh Token
| | Access Token | Refresh Token |
|---|---|---|
| 역할 | 실제 API 이용 출입증 | Access 재발급용 교환권 |
| 만료 | 짧게 (15분~1시간) | 길게 (1~2주) |
| 전송 | 매 API 요청 헤더 | Access 만료 시에만 서버로 |

- JWT는 로그아웃해도 **만료 전까지 유효** → 짧은 Access + Refresh로 보완
- Refresh 토큰의 폐기·재사용 감지 같은 **상태 관리**가 필요해서 Redis 등 서버 저장소를 함께 쓰기도 함

---

## 5. 세션 (SessionMiddleware)

HTTP는 stateless → 서버가 쿠키를 주고, 클라이언트가 매번 그 쿠키를 다시 보내 "같은 사용자"임을 알림.

```python
from starlette.middleware.sessions import SessionMiddleware   # pip install itsdangerous 필요

app.add_middleware(SessionMiddleware, secret_key=os.environ["SECRET_KEY"])

@app.post("/set/")
async def set_session(request: Request):
    request.session["username"] = "john"       # 세션에 저장
    return {"message": "Session value set"}

@app.get("/get/")
async def get_session(request: Request):
    return {"username": request.session.get("username", "Guest")}   # 없으면 Guest
```

### 쿠키 구조
```
session=eyJ1c2VybmFtZSI6ICJqb2huIn0=.aw_j6g.GxIbbThZ…; Max-Age=1209600; httponly; samesite=lax
        └─ 데이터(Base64) ─────────┘ └타임스탬프┘└─ 서명 ─┘   └ 기본 14일 ┘
```
- **암호화가 아니라 서명**: 첫 부분을 디코딩하면 `{"username":"john"}`이 그대로 보임
- 값을 `admin`으로 바꾼 위조 쿠키 → 서명 불일치 → 세션 무시(`Guest`)

### 🚨 secret_key 환경변수 함정
```python
SECRET_KEY = os.environ.get("SECRET_KEY")   # ❌ 없으면 None → 문자열 "None"이 키가 됨 (에러 없이 실행!)
SECRET_KEY = os.environ["SECRET_KEY"]       # ✅ 없으면 KeyError → 서버가 아예 안 켜짐
```
```powershell
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
```

### 세션 vs JWT
| 항목 | 세션 | JWT |
|---|---|---|
| 상태 | stateful (Redis/DB 저장소) * | stateless (토큰에 정보) |
| 로그아웃 | 서버에서 강제 만료 쉬움 | 만료 전까지 막기 어려움 |
| 확장성 | 서버들이 세션 저장소 공유 | 키만 공유하면 됨 |
| 잘 맞는 곳 | 웹 브라우저(쿠키) | 모바일 · SPA · 서버 여러 대 |

\* Starlette `SessionMiddleware`는 데이터를 쿠키에 서명해 담는 "쿠키 세션"이라 서버 저장소가 없음

---

## 6. 세 방식 한눈에 비교

| | Basic | JWT | Session |
|---|---|---|---|
| 매 요청에 보내는 것 | `Authorization: Basic base64(id:pw)` | `Authorization: Bearer 토큰` | `Cookie: session=…` |
| 서버 저장 | 없음 | 없음 (토큰에 정보+서명) | 없음 (Starlette: 서명된 쿠키) |
| 내용이 보이나 | 보임 | payload 보임 | 보임 |
| 위조 방지 | — (비번 자체를 보냄) | 서명 (SECRET_KEY) | 서명 (secret_key) |
| 만료 | 개념 없음 | `exp` 클레임 | `Max-Age` (기본 14일) |
| 핵심 코드 | `HTTPBasic`, `Depends` | `jwt.encode/decode`, `OAuth2PasswordBearer` | `SessionMiddleware`, `request.session` |

**4대 원칙**
1. **Base64는 암호화가 아니다** — Basic 헤더, JWT Payload, 세션 쿠키 모두 누구나 읽음
2. **서명은 위조를 막는다** — 비밀키 없이는 내용을 바꿀 수 없음
3. **비밀키가 전부다** — 32바이트 이상, 코드에 직접 쓰지 말고, 없으면 서버가 안 켜지게
4. **만료 시간을 꼭 넣는다** — JWT `exp`, 세션 `Max-Age`

### 🛠 curl / Postman 팁
| 작업 | curl | Postman |
|---|---|---|
| Basic | `-u alice:password` | Authorization 탭 → Basic Auth |
| JWT | `-H "Authorization: Bearer 토큰"` | Authorization 탭 → Bearer Token |
| 쿠키 | `-c cookies.txt` 저장 / `-b cookies.txt` 전송 | 자동 저장·전송 |

> Windows PowerShell에서는 `curl` 대신 **`curl.exe`** (curl은 Invoke-WebRequest 별칭)

---

## 7. 노트 바로잡기 ✏️

- JWT 장점 **확장성**: 별도 저장소가 "필요하다" → **필요 없다**
- Basic 인증 401 응답의 헤더는 `WWW-Authorization`이 아니라 **`WWW-Authenticate`** (서버 → 클라이언트 방향)
- 02 생각해보기 2번: `WWW-Authenticate`를 빼면 비밀번호가 틀렸을 때 브라우저가 **로그인 창을 다시 띄우지 않음**
- 03 생각해보기 3번 추측 정답: `ExpiredSignatureError`가 `InvalidTokenError`의 **자식 클래스**라서 부모를 먼저 잡으면 전부 invalid
- Refresh/Access 토큰에 Redis를 쓰는 이유는 "시간이 오래 걸려서"가 아니라 **토큰 폐기·로그아웃·재사용 감지 같은 상태 관리**가 필요해서
- 04 TODO 6: 안내된 응답은 `{"message": f"Welcome, {user['username']}"}` → 현재 코드 메시지가 달라 채점 시 확인 필요

---

## 8. 전체 흐름 한눈에 보기 (Basic + JWT + Session 통합 예제)

```python
# =====================================================================
#  인증과 세션 — 세 가지 방식을 한 파일에 모은 정리용 예제
#  실행 : $env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
#         uvicorn main:app --reload
#  설치 : pip install fastapi uvicorn pyjwt bcrypt itsdangerous
# =====================================================================
import os
import secrets
from datetime import datetime, timedelta, timezone

import bcrypt
import jwt
from jwt import ExpiredSignatureError, InvalidTokenError
from fastapi import Depends, FastAPI, HTTPException, Request
from fastapi.security import (
    HTTPBasic, HTTPBasicCredentials,               # Basic 인증용
    OAuth2PasswordBearer, OAuth2PasswordRequestForm,  # JWT(Bearer) 인증용
)
from starlette.middleware.sessions import SessionMiddleware  # 세션용 (itsdangerous 필요)

# ---------------------------------------------------------------------
# 0. 공통 설정 — 비밀키는 환경변수에서. 없으면 KeyError로 서버가 안 켜짐(안전)
#    os.environ.get()을 쓰면 None → "None"이 키가 되는 함정!
# ---------------------------------------------------------------------
SECRET_KEY = os.environ["SECRET_KEY"]          # 32바이트 이상 랜덤 문자열 권장
ALGORITHM = "HS256"                            # 비밀키 1개로 서명·검증하는 대칭키 방식
ACCESS_TOKEN_EXPIRE_MINUTES = 30               # 액세스 토큰은 짧게

app = FastAPI(title="인증과 세션 정리")

# 세션 미들웨어: request.session 사용 가능. 데이터는 '서명된 쿠키'에 저장(암호화 X)
app.add_middleware(SessionMiddleware, secret_key=SECRET_KEY)

# ---------------------------------------------------------------------
# 1. 비밀번호 저장 — 평문 저장 금지, bcrypt 해시로 저장
#    bcrypt: 랜덤 salt + 느린 계산 → 같은 비번도 매번 다른 해시
# ---------------------------------------------------------------------
def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt()).decode()

def verify_password(plain: str, hashed: str) -> bool:
    # 해시 안에 저장된 salt·cost를 꺼내 같은 방식으로 다시 계산해 비교
    return bcrypt.checkpw(plain.encode(), hashed.encode())

USERS_DB = {
    "alice": {"username": "alice", "hashed_password": hash_password("password"), "role": "user"},
    "admin": {"username": "admin", "hashed_password": hash_password("admin1234"), "role": "admin"},
}

# =====================================================================
# 2. [Basic 인증] 매 요청마다 Authorization: Basic base64(id:pw)
# =====================================================================
basic_security = HTTPBasic()   # 헤더 검사 '검문소'. 헤더가 없으면 여기서 바로 401

def get_basic_user(credentials: HTTPBasicCredentials = Depends(basic_security)) -> str:
    # credentials: HTTPBasic이 Base64를 풀어 username/password로 담아준 '신분증'
    user = USERS_DB.get(credentials.username)
    # 없는 아이디여도 비교를 한 번 수행 → 응답 시간으로 아이디 존재 여부를 숨김
    dummy = hash_password("dummy-password") if user is None else user["hashed_password"]
    ok = verify_password(credentials.password, dummy)
    if user is None or not ok:
        # WWW-Authenticate: Basic → 브라우저가 로그인 창을 다시 띄움
        raise HTTPException(401, "Unauthorized", headers={"WWW-Authenticate": "Basic"})
    return credentials.username

@app.get("/basic/me")
def basic_me(username: str = Depends(get_basic_user)):
    # 의존성 체인: basic_security → get_basic_user → basic_me (인증이 먼저 실행됨)
    return {"username": username}

# =====================================================================
# 3. [JWT 인증] 로그인으로 토큰 발급 → 이후 Authorization: Bearer <토큰>
# =====================================================================
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
# ↑ 헤더에서 'Bearer ' 떼고 토큰 문자열만 꺼내줌. 검증은 하지 않음!
#   tokenUrl 덕분에 /docs에 [Authorize] 로그인 버튼이 자동 생성됨

def credentials_error(detail: str) -> HTTPException:
    return HTTPException(401, detail, headers={"WWW-Authenticate": "Bearer"})

def create_access_token(data: dict,
                        expires_delta: timedelta = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)) -> str:
    payload = data.copy()                         # 원본 dict를 바꾸지 않기
    now = datetime.now(timezone.utc)              # utcnow() 대신 timezone 포함
    payload.update({"iat": now, "exp": now + expires_delta})   # 발급·만료 클레임 추가
    # Header.Payload를 Base64url로 만들고, SECRET_KEY로 HMAC-SHA256 서명을 붙임
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

@app.post("/token")
def login(form: OAuth2PasswordRequestForm = Depends()):
    # form 형식(username, password)으로 로그인 → 성공 시 토큰 발급
    user = USERS_DB.get(form.username)
    if user is None or not verify_password(form.password, user["hashed_password"]):
        # 아이디/비번 중 무엇이 틀렸는지 알려주지 않음 (정보 노출 방지)
        raise credentials_error("Incorrect username or password")
    # sub는 반드시 문자열. payload는 누구나 읽으므로 비밀번호 등은 절대 넣지 않음
    token = create_access_token({"sub": user["username"], "role": user["role"]})
    return {"access_token": token, "token_type": "bearer"}

def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    try:
        # 서명 재계산·비교 → exp 확인까지 한 줄로. algorithms 인자는 필수
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except ExpiredSignatureError:          # 하위 예외를 먼저 잡아야 '만료'를 구분 가능
        raise credentials_error("Token has expired")
    except InvalidTokenError:              # 위조·다른 키·형식 오류 등 나머지 전부
        raise credentials_error("Invalid token")
    # payload만 믿지 않고 DB 재조회 → 권한 변경·계정 삭제 반영
    user = USERS_DB.get(payload.get("sub"))
    if user is None:
        raise credentials_error("User not found")
    return user

def require_admin(user: dict = Depends(get_current_user)) -> dict:
    # 인증(누구인지, 401) 통과 후 인가(권한, 403) 검사
    if user["role"] != "admin":
        raise HTTPException(403, "Admin only")
    return user

@app.get("/me")
def read_me(user: dict = Depends(get_current_user)):
    return {"username": user["username"], "role": user["role"]}   # 해시는 응답에서 제외

@app.get("/admin")
def admin_only(user: dict = Depends(require_admin)):
    # 체인: oauth2_scheme → get_current_user → require_admin → admin_only
    return {"message": f"Welcome, {user['username']}"}

# =====================================================================
# 4. [세션] 쿠키로 같은 사용자임을 기억 (브라우저 웹사이트에 적합)
# =====================================================================
@app.post("/session/login")
def session_login(request: Request, form: OAuth2PasswordRequestForm = Depends()):
    user = USERS_DB.get(form.username)
    if user is None or not verify_password(form.password, user["hashed_password"]):
        raise HTTPException(401, "Incorrect username or password")
    # 응답에 Set-Cookie: session=데이터(Base64).타임스탬프.서명 이 실림
    request.session["username"] = user["username"]   # 민감정보는 넣지 않기(내용이 보임)
    return {"message": "Session value set"}

@app.get("/session/me")
def session_me(request: Request):
    # 쿠키 서명이 맞으면 값 사용, 위조됐거나 없으면 빈 세션 → Guest
    return {"username": request.session.get("username", "Guest")}

@app.post("/session/logout")
def session_logout(request: Request):
    request.session.clear()   # 쿠키 삭제 (단, 복사해 둔 쿠키는 Max-Age까지 유효)
    return {"message": "Logged out"}

# ---------------------------------------------------------------------
# 테스트 (PowerShell은 curl.exe)
#  Basic  : curl.exe http://127.0.0.1:8000/basic/me -u alice:password
#  JWT    : curl.exe -X POST http://127.0.0.1:8000/token -d "username=alice&password=password"
#           curl.exe http://127.0.0.1:8000/me -H "Authorization: Bearer <토큰>"
#  Session: curl.exe -X POST http://127.0.0.1:8000/session/login -d "username=alice&password=password" -c cookies.txt
#           curl.exe http://127.0.0.1:8000/session/me -b cookies.txt
# ---------------------------------------------------------------------
```
