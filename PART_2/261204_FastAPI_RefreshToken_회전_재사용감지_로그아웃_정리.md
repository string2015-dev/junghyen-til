# Refresh Token — 회전 · 재사용 감지 · 로그아웃 정리

## 학습 목표
- access token 하나로는 **안전(짧게)** 과 **편리(길게)** 를 동시에 얻을 수 없는 이유를 설명할 수 있다.
- refresh token을 서버에 저장(`jti`)하고 **회전(Rotation)** 과 **재사용 감지(Reuse Detection)** 를 구현할 수 있다.
- 로그아웃이 refresh만 끊고 access는 남는 이유(한계)를 설명할 수 있다.

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 요약 |
|---|---|
| Access Token | API 호출용 **단기 출입증** (15분). 서버 저장 ❌ → 서명·exp만 검사 |
| Refresh Token | access 재발급용 **장기 교환권** (7일). 서버 저장 ✅ → 폐기 가능 |
| `type` 클레임 | `"access"` / `"refresh"` — 두 토큰을 **바꿔 쓰지 못하게** 막는 표시 |
| `jti` (JWT ID) | 토큰마다 붙는 **고유 일련번호** (`uuid4().hex`). 서버 저장소의 키 |
| `family` | 한 번의 로그인(기기 하나)에서 회전으로 이어진 토큰 **묶음 ID** |
| `REFRESH_STORE` | 서버 쪽 refresh 기록 `jti → {username, family, revoked, reason}` (실무: DB/Redis) |
| Rotation (회전) | refresh를 **한 번 쓰면 폐기**(`rotated`)하고 새 refresh를 함께 발급 |
| Reuse Detection | 이미 `rotated`된 refresh가 또 오면 **탈취로 판단** → family 전체 폐기 |
| `revoke_family` | 같은 family의 살아 있는 토큰을 모두 `revoked=True` 로 |
| `reason` | `None` / `"rotated"` / `"logout"` / `"reuse"` — 왜 폐기됐는지 |
| Blacklist | 만료 전이지만 **사용 금지**한 토큰 목록 (access 즉시 차단용) |
| HttpOnly 쿠키 | JS로 읽을 수 없는 쿠키 → 웹에서 refresh 보관 위치로 많이 씀 |
| Sliding / Absolute 만료 | 쓸 때마다 연장되는 만료 / 최초 로그인 기준 고정 최대 수명 |

---

## 1. 왜 토큰이 두 개일까?

| 방식 | 결과 |
|---|---|
| access만 **15분** | 안전하지만 15분마다 다시 로그인 → **불편** |
| access만 **7일** | 편하지만 탈취되면 7일간 막을 수 없음 → **위험** |
| **access 15분 + refresh 7일** | API는 짧게, 로그인 유지는 서버가 통제 → **안전 + 편리** |

> 💡 **비유** — access = **1일 출입증**(문마다 보여 줌, 자주 노출) / refresh = **사원증**(재발급 창구에서만 꺼냄, 덜 노출).
> 회사(서버)는 **사원증 명단만** 관리 → 분실 신고(로그아웃·폐기)하면 즉시 정지. 출입증 명단은 없음.

| | Access Token | Refresh Token |
|---|---|---|
| 용도 | API 호출 (`/me` …) | 새 access 발급 (`/refresh`) |
| 보내는 곳 | 매 요청 `Authorization: Bearer` | `/refresh`, `/logout` 에만 |
| payload | `sub, role, type, exp` | `sub, type, jti, family, exp` |
| 서버 저장 | ❌ (stateless) | ✅ `REFRESH_STORE[jti]` |
| 탈취되면 | 최대 15분 피해 | 회전 + 재사용 감지로 차단 |

---

## 2. 전체 흐름

```
① POST /token (alice/password) → A1(15분) + R1(7일)      ※ R1 저장, family F 새로 생성
② GET /me  Bearer A1            → 200
   ⏱ 15분 경과
③ GET /me  Bearer A1            → 401 Token has expired
④ POST /refresh {R1}            → A2 + R2                ※ R1 = rotated, R2는 같은 F
⑤ GET /me  Bearer A2            → 200   (③~⑤ 반복 → 7일 안에 한 번이라도 쓰면 로그인 유지)
⑥ POST /logout {R}              → family F 전체 폐기
```
- 사용자는 ③~④ 사이에 **아무것도 하지 않음** → 클라이언트가 401 `Token has expired`를 받으면 자동으로 `/refresh` 후 재요청

---

## 3. 가장 중요한 3가지

### ① Rotation — refresh는 일회용

```
R1 ──/refresh──▶ (R1: rotated) ──▶ A2 + R2
R2 ──/refresh──▶ (R2: rotated) ──▶ A3 + R3
```

**회전이 없을 때** (같은 R1을 7일 내내 사용)
```
월  정상 사용자  R1 → 새 access
화  공격자      R1 복사 → 새 access   (서버: 정상 요청으로 보임)
수  정상 사용자  R1 → 새 access
목  공격자      R1 → 새 access        → 7일 내내 둘 다 사용, 서버는 구분 불가
```

### ② Reuse Detection — 두 번째로 쓰는 순간 들킨다

**회전이 있을 때**
```
월  정상 사용자  R1 → A2 + R2                 (R1 = 사용 완료 rotated)
화  공격자      R1 복사본 제출
               서버: "R1은 이미 쓴 토큰" → 탈취 판단 → family F 전체 폐기 → 401 reuse detected
화  정상 사용자  R2 → 401 Refresh token revoked → 다시 로그인
```
- 공격자가 먼저 쓰든, 정상 사용자가 먼저 쓰든 **두 번째 사용 시점**에 감지 → 공격자도 결국 차단
- 서버는 누가 진짜인지 모름 → **안전한 쪽(family 전체 폐기)** 선택
- **family 단위** 폐기 → 다른 기기(다른 family G) 로그인은 영향 없음

### ③ 로그아웃과 그 한계

```
POST /logout {R3}     → revoke_family(F, "logout")
POST /refresh R3      → 401 Refresh token revoked     ✓ 더 이상 새 access 못 받음
GET /me (기존 A3)      → 200  ← 아직 유효!
```
- access는 서버에 저장하지 않음 → 서명 + exp만 맞으면 통과 → **만료될 때까지 살아 있음**
- 줄이는 법: ① access 수명을 더 짧게(5분) ② access에도 `jti`를 넣고 로그아웃 시 **blacklist(Redis)** 에 등록

---

## 4. `POST /refresh` 검사 순서 (TODO 6 ★)

| 순서 | 검사 | 실패 시 401 |
|---|---|---|
| ① | `jwt.decode` 서명·만료 | `Refresh token has expired` / `Invalid token` |
| ② | `type == "refresh"` ? | `Invalid token type` |
| ③ | `jti`가 `REFRESH_STORE`에 있나? | `Invalid refresh token` |
| ④ | `revoked` 인가? | `rotated` → family 폐기 + `Refresh token reuse detected` / 그 외 → `Refresh token revoked` |
| ⑤ | 회전: 이 jti를 `revoked=True, "rotated"` | — |
| ⑥ | `issue_tokens(user, family=F)` | 200 새 토큰 쌍 |

- ①② = `decode_token`이 **토큰만 보고** 판단 / ③④ = **서버 저장소를 봐야** 판단 → 이 단계가 있어서 로그아웃·폐기가 가능
- **⑤를 ⑥보다 먼저** → 같은 refresh로 동시에 두 번 요청해도 두 번째는 ④에서 막힘
- 새 토큰은 **같은 family** 로 발급 (계보 유지)

### 핵심 코드
```python
payload = decode_token(body.refresh_token, "refresh")          # ①②
record = REFRESH_STORE.get(payload["jti"])
if record is None:                                              # ③
    raise unauthorized("Invalid refresh token")
if record["revoked"]:                                           # ④
    if record["reason"] == "rotated":                           #   이미 쓴 토큰이 또 옴 = 탈취
        revoke_family(record["family"], "reuse")
        raise unauthorized("Refresh token reuse detected")
    raise unauthorized("Refresh token revoked")                 #   logout / reuse
record["revoked"], record["reason"] = True, "rotated"           # ⑤ 회전
return issue_tokens(user, family=record["family"])              # ⑥ 같은 family
```

---

## 5. 응답 지도

| 요청 | 상황 | 응답 |
|---|---|---|
| `POST /token` | 정상 / 비번 틀림 | 200 토큰 쌍 / 401 `Incorrect username or password` |
| `GET /me` | access / **refresh로 호출** / access 만료 | 200 / 401 `Invalid token type` / 401 `Token has expired` |
| `POST /refresh` | 정상 | 200 새 access + **새 refresh** |
| `POST /refresh` | **access를 넣음** | 401 `Invalid token type` |
| `POST /refresh` | 이미 쓴 refresh | 401 `Refresh token reuse detected` |
| `POST /refresh` | 재사용 감지 후 최신 / 로그아웃한 refresh | 401 `Refresh token revoked` |
| `POST /refresh` | refresh 만료 / 없는 jti / 변조 | 401 `Refresh token has expired` / `Invalid refresh token` / `Invalid token` |
| `POST /logout` | refresh로 요청 | 200 `{"message": "logged out"}` |

> 모든 401에는 `WWW-Authenticate: Bearer` 헤더 (`unauthorized()` 함수)

---

## 6. refresh token 보관 위치

| | JSON 본문 (이 실습) | HttpOnly 쿠키 (웹 실무) |
|---|---|---|
| 전달 | 본문 `{"refresh_token": …}` | `Set-Cookie: refresh_token=…; HttpOnly; Secure; SameSite=Strict; Path=/refresh` |
| XSS | localStorage에 두면 탈취 가능 ⚠ | JS로 못 읽음 ✓ |
| CSRF | 해당 없음 ✓ | SameSite · Path로 대비 ⚠ |
| 잘 맞는 곳 | 모바일 앱 · Postman 학습 | 브라우저 웹 서비스 |

- `/refresh` 검사 로직은 같고 **전달 방법만** 다름
- access는 localStorage ❌ → 앱 메모리(변수)에 두고, 새로고침하면 `/refresh`로 다시 받기
- 로컬 개발(http)은 `secure=False` 로 해야 쿠키 저장됨

---

## 7. 실무 체크리스트 (수명주기 순서)

| 단계 | 할 일 |
|---|---|
| ① 발급 | access 5~30분 · refresh 7~30일 / `type` 클레임 / refresh에 `jti`·`family` |
| ② 저장 | refresh는 서버(DB·Redis)에 / (선택) 원문 대신 **해시** 저장 / dict는 재시작하면 사라짐 |
| ③ 재발급 | 회전 / 같은 family 유지 / 재사용 감지 → family 폐기 |
| ④ 폐기 | 로그아웃 → family 폐기 / 비번 변경·계정 정지 → 그 사용자 refresh 전부 |
| ⑤ 클라이언트 | 웹은 HttpOnly·Secure 쿠키 / access는 메모리 / 401 expired → `/refresh` 후 재요청 |

---

## 8. Postman 검증 순서

컬렉션 Variables에 `access`, `refresh`, `old_refresh` 추가 (값은 비워 둠)

| # | 요청 | 결과 | 변수 (요청 후) |
|---|---|---|---|
| ① | `POST /token` (x-www-form-urlencoded) | 200 | A1 · R1 · — |
| ② | `GET /me` Bearer `{{access}}` | 200 | A1 · R1 · — |
| ③ | `GET /me` Bearer `{{refresh}}` | 401 Invalid token type | A1 · R1 · — |
| ④ | `POST /refresh` `{"refresh_token":"{{refresh}}"}` | 200 회전 | A2 · R2 · R1 |
| ⑤ | `POST /refresh` `{{old_refresh}}` | 401 reuse detected | A2 · R2 · R1 |
| ⑥ | ④ 다시 Send | 401 revoked | A2 · R2 · R1 |
| ⑦ | ① Send → `POST /logout` | 200 logged out | A3 · R3 · R1 |
| ⑧ | ④ Send / ② Send | 401 revoked / **200** | A3 · R3 · R1 |

```javascript
// ① 로그인 Post-response
const b = pm.response.json();
pm.collectionVariables.set("access", b.access_token);
pm.collectionVariables.set("refresh", b.refresh_token);

// ④ 재발급 Post-response — 200일 때만 갈아 끼우고 옛 refresh는 보관
if (pm.response.code === 200) {
  const b = pm.response.json();
  pm.collectionVariables.set("old_refresh", pm.collectionVariables.get("refresh"));
  pm.collectionVariables.set("access", b.access_token);
  pm.collectionVariables.set("refresh", b.refresh_token);
}
```
> access 만료를 직접 보려면 `ACCESS_TOKEN_EXPIRE = timedelta(seconds=20)` → 20초 뒤 ② → `Token has expired` → ④ → ② 다시 200

---

## 9. 내가 찾아본 것 (수업 중 모르는 것 정리)

### Refresh Token이란?
- 만료된 출입증(access)을 **재로그인 없이** 새로 받기 위해 서버에 내는 **장기 교환권**
- 보안과 편의성이라는 상충하는 목표 때문에 토큰을 두 종류로 분리
  - Access: 기능 요청마다 제출하는 단기 출입증, 15분~1시간
  - Refresh: 재발급 요청에만 쓰는 장기 교환권, 7~30일
- 이점: **보안성**(가장 자주 노출되는 access 수명 최소화) · **사용자 경험**(백그라운드 자동 연장) · **중앙 통제**(서버 DB에서 강제 폐기 → 특정 기기 로그아웃)

### Rotation
- access를 갱신할 때 **refresh까지 함께 교체** → 하나의 refresh를 일회용으로 제한
- 해커가 훔쳐 가도 정상 사용자와 해커 중 **한 명만** 그 토큰을 쓸 수 있음
- 이점: **탈취 감지**(폐기된 R1 재사용 포착) · **연쇄 차단**(같은 family의 R2까지 폐기 → 양쪽 강제 로그아웃) · **피해 시간 단축**

### JTI (JWT ID)
- 토큰 각각에 붙는 **고유 일련번호** (표준 클레임). 같은 내용·같은 시간에 발급돼도 개별 식별 가능
- stateless인 JWT에서 **특정 토큰만** 골라 폐기하거나 중복 사용을 막는 식별자
- 값은 보통 **UUID** (전 세계 중복 없는 무작위 문자열)
- **Blacklist**: 만료 전이지만 사용 금지한 jti 목록 (로그아웃 시 Redis에 등록)
- **Whitelist**: 정상 사용 허용된 jti 목록 (회전 시 재사용 판별에 사용)
- 이점: 사용자(`sub`) 단위가 아닌 **토큰 단위 통제** · **재전송 공격(Replay Attack)** 방지

### 발급 원리
1. 자격 증명 확인 (아이디·비번 로그인 성공)
2. 토큰 생성 — **JWT 방식**(만료·jti를 담아 서명, 검증 빠름) / **Opaque 방식**(의미 없는 무작위 문자열, 탈취돼도 해독 불가)
3. 서버 저장소 기록 — 토큰(또는 해시) + 사용자 ID + 만료를 DB/Redis에
4. 안전 전달 — HttpOnly 쿠키로 응답
- 이점: 서버가 원본을 기록 → **강제 폐기 권한** / 난수·서명 → **위변조·추측 차단**

### 만료 방식 — Sliding vs Absolute
| | 비활성 만료 (Sliding, Idle Timeout) | 절대 만료 (Absolute, Max Lifetime) |
|---|---|---|
| 기준 | 갱신할 때마다 현재 시각 기준 연장 | 최초 로그인 시각 기준 **고정** |
| 회전 시 | 새로 갱신됨 | R1→R2→R3로 바뀌어도 **절대 안 늘어남** |
- 실무: 두 기준을 **함께** 비교
- 이점: **무한 로그인 방지** · **주기적 재인증 강제** · **방치된 세션 자동 정리**

### Family
- 최초 로그인 1번에서 회전으로 이어지는 refresh들의 **공통 그룹 ID** (토큰이 바뀌어도 끝까지 유지)
- DB에 `jti`와 함께 `family_id` 컬럼으로 저장 / PC(F1)·폰(F2)은 별도 family
- 이점: 해커·사용자 **동시 차단** · `user_id` 기준이 아니라 family 기준이라 **다른 기기 세션 보호**

### 토큰 생성 방식 — 실시간 vs 사전 생성
| | 실시간 생성 (On-demand) | 사전 생성 (Pre-generated) |
|---|---|---|
| 방법 | R1이 오면 그 순간 R2를 만들어 기록 | 다음 차례 토큰까지 미리 만들어 저장 |
| 장점 | 미사용 토큰이 없어 DB 유출 시 노출 최소 · 최신 권한 반영 | 응답 유실 시 재전송 쉬움 · 응답 빠름 |
- 현대는 **실시간 생성**이 주류: 생성 비용이 1ms 미만이라 속도 이점이 무의미 / 짧은 유예기간만 더하면 네트워크 끊김도 해결

### 생성 순서 — 부모 → 자식
```
1. user_id 확정 (DB에서 아이디·비번 검증)
2. family_id 생성 (이번 로그인 = 기기 하나)
3. jti 생성 (이번 refresh 하나의 번호)
4. refresh 조립·저장 (user_id + family_id + jti + exp)
5. access 조립 → 둘 다 응답
회전 시: 1·2 생략 → 기존 jti 폐기 + 새 jti → 새 refresh·access
```
- 이유: payload에 식별자가 다 들어가야 **서명 완료** 가능 / family가 먼저 고정돼야 자식 토큰이 **같은 부모에 귀속**

### 최신 토큰 하나만 덮어쓰면 안 되는 이유
- **최신만 저장**: 해커가 R1→R2 갱신 → DB에 R2만 남음 → 뒤늦게 온 사용자의 R1은 "없는 토큰" 에러만 남 → **해커는 R2로 계속 활동**
- **family 유지**: DB에 `F1: R1(폐기) · R2(유효)` 계보가 남음 → R1이 오면 F1을 찾아 **해커가 든 R2까지 폐기**

---

## 10. 노트 바로잡기 ✏️

- `main.py` 상단 수명이 `ACCESS 1분 · REFRESH 1일` → 개념.md·그림은 **15분 · 7일**, `expires_in`도 900이 아니라 **60**이 됨 (채점 시 확인)
- `main.py` 로그아웃 주석 "모든 상태정보를 바꿔버린다" → 실제로는 **그 refresh의 family만** 폐기 (다른 기기 유지)
- `decode_token`의 "토큰 타입이 맞지 않을때???" → 서명은 같은 `SECRET_KEY`라 통과하므로, refresh로 `/me`를 부르거나 access로 `/refresh`를 부르는 **바꿔 쓰기**를 여기서 막음
- Rotation의 "피해 시간 단축(수십 분 이내 무력화)" → **정상 사용자가 다시 refresh를 쓸 때** 감지됨. 사용자가 앱을 안 쓰면 그동안 해커는 계속 갱신 가능 → 그래서 **절대 만료**가 함께 필요
- 이 실습은 회전할 때마다 새 refresh가 **발급 시점부터 다시 7일** → Sliding 만료만 있는 구조 (절대 만료 없음 → 이론상 무한 로그인)
- Whitelist를 "새로 발급한 jti만 기록"으로 이해하면 재사용 감지 불가 → 이 실습의 `REFRESH_STORE`는 **rotated된 jti도 지우지 않고 남겨 둠** (그래야 R1 재사용을 알아챔)
- 오타: 냅→앱 · Oqapue→**Opaque** · 결리→격리 · 회번→회전 · 15~1시간→**15분**~1시간 · 7~30→7~30**일**

---

## 11. 전체 흐름 한눈에 보기 (완성 main.py)

```python
# =====================================================================
#  Refresh Token — 회전(rotation) + 재사용 감지(reuse detection) + 로그아웃
#  실행 : uvicorn main:app --reload        채점 : pytest -v (14개)
#  사용자 : alice / password
# =====================================================================
import os
import uuid
from datetime import datetime, timedelta, timezone

import bcrypt
import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jwt import ExpiredSignatureError, InvalidTokenError
from pydantic import BaseModel

SECRET_KEY = os.environ.get("JWT_SECRET_KEY", "dev-only-secret-key-change-me-0123456789")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE = timedelta(minutes=15)   # 짧게: 탈취돼도 피해 시간이 짧음 (매 요청 노출)
REFRESH_TOKEN_EXPIRE = timedelta(days=7)      # 길게: 그동안 다시 로그인할 필요 없음 (가끔만 노출)

app = FastAPI(title="인증 07 - Refresh Token")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")   # Bearer 헤더에서 토큰 문자열만 꺼냄


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt()).decode()


USERS_DB = {
    "alice": {"username": "alice", "hashed_password": hash_password("password"), "role": "user"},
}

# ---------------------------------------------------------------------
# 서버 쪽 refresh 저장소 (실무: DB 테이블 / Redis)
#   jti → {"username", "family", "revoked", "reason"}
#   ※ 쓴(rotated) 토큰도 지우지 않고 남겨 둠 → 그래야 '재사용'을 알아챌 수 있음
#   ※ access는 저장하지 않음 → 그래서 로그아웃해도 만료까지 유효
# ---------------------------------------------------------------------
REFRESH_STORE: dict[str, dict] = {}


class RefreshIn(BaseModel):          # /refresh, /logout 요청 본문 {"refresh_token": "..."}
    refresh_token: str


def now() -> datetime:
    return datetime.now(timezone.utc)


def unauthorized(detail: str) -> HTTPException:
    # 모든 401에 WWW-Authenticate: Bearer 헤더를 붙여 주는 공용 함수
    return HTTPException(status_code=401, detail=detail, headers={"WWW-Authenticate": "Bearer"})


# =====================================================================
# 1. 발급
# =====================================================================
def create_access_token(username: str, role: str, expires: timedelta = ACCESS_TOKEN_EXPIRE) -> str:
    # type="access" → refresh와 구분하는 표시. 서버에 기록하지 않음(stateless)
    payload = {"sub": username, "role": role, "type": "access", "exp": now() + expires}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def create_refresh_token(username: str, family: str | None = None,
                         expires: timedelta = REFRESH_TOKEN_EXPIRE) -> str:
    jti = uuid.uuid4().hex                  # ① 토큰마다 고유 번호
    family = family or uuid.uuid4().hex     # ② 새 로그인이면 새 family, 회전이면 기존 family 이어받기
    REFRESH_STORE[jti] = {                  # ③ 서버에 기록 → 나중에 폐기 표시 가능
        "username": username, "family": family, "revoked": False, "reason": None,
    }
    # ④ jti·family를 payload에 넣어 서명 (식별자가 먼저 만들어져야 서명 가능 = 생성 순서)
    payload = {"sub": username, "type": "refresh", "jti": jti, "family": family,
               "exp": now() + expires}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def issue_tokens(user: dict, family: str | None = None) -> dict:
    # 로그인(/token)과 재발급(/refresh)이 같이 쓰는 함수
    #   로그인: family=None → 새 family / 재발급: family=F → 같은 family 유지
    return {
        "access_token": create_access_token(user["username"], user["role"]),
        "refresh_token": create_refresh_token(user["username"], family),
        "token_type": "bearer",
        "expires_in": int(ACCESS_TOKEN_EXPIRE.total_seconds()),   # 900
    }


# =====================================================================
# 2. 검증 — 토큰만 보고 판단하는 단계 (서명 · 만료 · type)
# =====================================================================
def decode_token(token: str, expected_type: str) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except ExpiredSignatureError:                       # 하위 예외(만료)를 먼저 잡기
        if expected_type == "access":
            raise unauthorized("Token has expired")     # 클라이언트: 이걸 받으면 /refresh 호출
        raise unauthorized("Refresh token has expired") # 이건 다시 로그인
    except InvalidTokenError:                           # 변조·다른 키·형식 오류
        raise unauthorized("Invalid token")
    # 두 토큰은 같은 SECRET_KEY로 서명 → 서명만으론 구분 불가 → type으로 바꿔 쓰기 차단
    if payload.get("type") != expected_type:
        raise unauthorized("Invalid token type")
    return payload


# =====================================================================
# 3. 폐기 — 같은 family(같은 로그인·기기)만 끊음. 다른 기기는 유지
# =====================================================================
def revoke_family(family: str, reason: str) -> None:
    for record in REFRESH_STORE.values():
        if record["family"] == family and not record["revoked"]:
            record["revoked"] = True
            record["reason"] = reason                   # "logout" 또는 "reuse"


def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    payload = decode_token(token, "access")             # refresh로 호출하면 Invalid token type
    user = USERS_DB.get(payload["sub"])
    if user is None:
        raise unauthorized("User not found")
    return user


# =====================================================================
# 4. 엔드포인트
# =====================================================================
@app.post("/token")
def login(form: OAuth2PasswordRequestForm = Depends()):
    user = USERS_DB.get(form.username)
    if user is None or not bcrypt.checkpw(form.password.encode(), user["hashed_password"].encode()):
        raise unauthorized("Incorrect username or password")
    return issue_tokens(user)                           # A1 + R1 (family F 새로 생성)


@app.post("/refresh")
def refresh(body: RefreshIn):
    # ①② 토큰만 보고: 서명·만료·type
    payload = decode_token(body.refresh_token, "refresh")

    # ③ 서버 저장소 조회: 우리가 발급한 토큰인가?
    record = REFRESH_STORE.get(payload["jti"])
    if record is None:
        raise unauthorized("Invalid refresh token")

    # ④ 이미 폐기된 토큰인가?
    if record["revoked"]:
        if record["reason"] == "rotated":
            # 한 번 쓴 토큰이 또 옴 = 누군가 복사해 둔 것 = 탈취 의심
            # 누가 진짜인지 모르니 그 로그인(family) 전체를 끊음 → 해커가 든 최신 토큰도 무효
            revoke_family(record["family"], "reuse")
            raise unauthorized("Refresh token reuse detected")
        raise unauthorized("Refresh token revoked")     # logout · reuse로 이미 끊긴 것

    # ⑤ 회전: 지금 쓴 refresh는 즉시 폐기 (⑥보다 먼저! 동시 요청 두 번째는 ④에서 막힘)
    record["revoked"] = True
    record["reason"] = "rotated"

    user = USERS_DB.get(payload["sub"])
    if user is None:
        raise unauthorized("User not found")

    # ⑥ 같은 family로 새 access + 새 refresh (계보 유지 → 재사용 시 추적 가능)
    return issue_tokens(user, family=record["family"])


@app.post("/logout")
def logout(body: RefreshIn):
    # refresh로만 로그아웃 가능 (access를 넣으면 Invalid token type)
    payload = decode_token(body.refresh_token, "refresh")
    record = REFRESH_STORE.get(payload["jti"])
    if record is not None:
        revoke_family(record["family"], "logout")       # 이 기기의 refresh 전부 폐기
    # ⚠ 이미 받은 access는 서버가 기억하지 않으므로 exp까지 계속 200 (로그아웃의 한계)
    #    → access를 짧게 / 즉시 차단이 필요하면 access jti를 blacklist(Redis)에 등록
    return {"message": "logged out"}


@app.get("/me")
def read_me(user: dict = Depends(get_current_user)):
    # 체인: oauth2_scheme → get_current_user(decode_token "access") → read_me
    return {"username": user["username"], "role": user["role"]}   # 해시는 응답에서 제외


# ---------------------------------------------------------------------
# 🤔 생각해 보기 — 내 답
#  1) access를 7일로 하면? → refresh는 필요 없지만, 탈취되면 7일간 서버가 막을 방법이 없음
#  2) refresh는 왜 저장? → jti로 찾아 폐기(로그아웃·재사용 감지)하려고
#     access는 왜 저장 X? → 매 요청마다 저장소 조회 없이 서명만으로 빠르게 검증(stateless)
#  3) 로그아웃했는데 /me가 200? → access는 저장 안 해서 exp까지 유효
#     → access 수명 단축 / access jti blacklist
#  4) 회전이 없으면? → 공격자와 사용자가 같은 R1을 7일 내내 함께 써도 서버는 구분 불가
# ---------------------------------------------------------------------
```
