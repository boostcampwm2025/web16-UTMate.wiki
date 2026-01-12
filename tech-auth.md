# 사용자 인증

## 기본 정보

- **작성자**: 이용우


---

## 로그인 전략

### OAuth
- UT 사이트 특정상 개발자 위주로 사용층이 형성 될 것이라고 판단.
- github OAuth로 로그인/회원가입이 가능하도록 구현.
- 현 상황에서는 로컬 로그인 없이 깃허브 로그인에 의존.

---

## JWT 전략

### 이중 토큰 전략 (Access + Refresh Token)

| 토큰              | 수명 | 용도                | 저장소        |
| ----------------- | ---- | ------------------- | ------------- |
| **Access Token**  | 15분 | API 요청 인증       | HttpOnly 쿠키 |
| **Refresh Token** | 7일  | Access Token 재발급 | HttpOnly 쿠키 |

**동작 흐름**:

```
1. 로그인 → Access Token + Refresh Token 발급
2. API 요청 → Access Token으로 인증
3. Access Token 만료 → Refresh Token으로 새 Access Token 요청
4. Refresh Token 만료 → 로그아웃 처리
```

### 쿠키 설정

Next.js 환경에서 SSR 환경에서 로컬스토리지를 사용하지 못하므로 모두 **HttpOnly 쿠키**로 저장:

```javascript
// 로그인 응답 - 서버 액션
res.cookie('access_token', token.accessToken, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  path: '/',
  maxAge: this.config.get<number>(ENV_KEYS.JWT_ACCESS_EXPIRES_IN)! * 1000,
});

res.cookie('refresh_token', token.refreshToken, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  path: '/api/auth/reissue',
  maxAge: this.config.get<number>(ENV_KEYS.JWT_REFRESH_EXPIRES_IN)! * 1000,
});
```

### RTR (Rotate Refresh Token) 전략

**개념**: Refresh Token 사용 후 새로운 Refresh Token을 발급하는 방식

**장점**:

- 같은 Refresh Token으로 여러 번 요청 시 비정상으로 판단
- 즉 Refresh Token이 탈취 되었는 지 감지 가능
- Refresh Token 또한 주기적으로 재발급하여 토큰 수명이 자동으로 갱신

---

## 구현 단계

### Server

#### passport
- 빠른 개발을 위해 passport 라이브러리 적극 활용

#### passport-github2
- 복잡한 OAuth2 인증 과정을 대신 처리해주는 라이브러리.

#### passport-jwt
- jwt 토큰 파싱, 유효성 검사 등을 처리하는 라이브러리.