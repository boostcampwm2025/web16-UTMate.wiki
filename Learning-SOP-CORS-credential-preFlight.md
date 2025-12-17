# 📚 SOP, CORS, Credentials, Preflight 학습

## 📋 기본 정보

- **작성자**: [김재민](https://github.com/jamjam94)
- **작성일**: 2025-12-18
- **카테고리**: HTTP, 웹 보안

---

## 🤔 배경 및 동기

iframe 기반 사용자 테스트 시스템 구현 중 크로스 오리진 문제를 마주쳤습니다.

**문제 상황**:
- Next.js 클라이언트(`localhost:8080`)에서 iframe으로 방방 클라이언트(`localhost:5173`)를 로드
- iframe 내 SDK가 서버(`localhost:3000`)로 세션 정보를 전송해야 함
- 쿠키는 Same-Origin Policy로 인해 크로스 오리진에서 자동 전송되지 않음

**해결 방안**:
- URL 파라미터로 세션 ID를 전달하고, SDK가 커스텀 헤더(`X-Session-Id`)로 서버에 전송
- 이 과정에서 CORS, Credentials, Preflight 개념을 체계적으로 학습

---

## 📖 학습 내용

### 핵심 개념

#### 1. 동일 출처 정책 (SOP, Same-Origin Policy)

먼저, **출처(Origin)**
브라우저는 보안을 위해 "같은 출처"에서 온 리소스끼리만 자유롭게 상호작용하도록 허용!

출처(Origin)의 3요소

- 프로토콜(Protocol): http://, https://
- 호스트(Host): example.com, sub.example.com
- 포트(Port): :80, :443, :8080 (명시되지 않으면 기본값 사용)

이 중 단 하나라도 다르면 브라우저는 이를 **Cross-Origin**로 간주하고 접근을 엄격히 제한

> SOP가 왜 있어야 할까?
> 예를 들어, 쿠키 정보를 악성 사이트에서 실행된 스크립트가 마음대로 읽어서,
> 위험한 요청을 보낼 수도 있기 때문입니다.
> 즉, 사용자의 민감한 정보를 보호하기 위한 브라우저의 최소한의 방어막입니다.

#### 2. CORS 허용의 핵심 헤더

브라우저가 보안을 위해 교차 출처 요청을 막더라도, **서버 측에서 "이 도메인은 안전하니 데이터를 줘도 돼!"라고 허락**해줄 수 있는데, 이때 사용하는 것이 바로 CORS 헤더입니다.

**핵심 CORS 응답 헤더**
서버가 브라우저에게 보내는 응답에는 보통 다음과 같은 헤더들이 포함됩니다.

- Access-Control-Allow-Origin: 가장 중요한 헤더로, 리소스 접근이 허용된 출처를 명시합니다. (예: https://example.com 또는 모든 출처를 의미하는 \*)

- Access-Control-Allow-Methods: GET, POST, PUT 등 어떤 HTTP 메서드를 허용할지 정합니다.

- Access-Control-Allow-Headers: 클라이언트가 요청 시 사용할 수 있는 커스텀 헤더를 지정합니다.

#### 3. 쿠키와 자격 증명 (Credentials)

CORS 설정만으로는 부족할 때가 있습니다. 바로 **쿠키**가 포함된 요청을 보낼 때 인데요.

**핵심**
기본적으로 브라우저는 교차 출처 요청(Cross-Origin Request)을 보낼 때 보안을 위해 쿠키를 자동으로 실어 보내지 않습니다. 또한 서버가 보내준 Set-Cookie 헤더도 무시합니다

이를 해결하려면 클라이언트와 서버가 서로 약속을 해야 합니다.

1. 클라이언트(브라우저): "나 이번 요청에 쿠키 담아서 보낼게!"라고 명시해야 합니다.

   - fetch(url, { credentials: 'include' })

2. 서버: "그래, 쿠키 담긴 요청 허용해줄게!"라고 응답 헤더에 적어줘야 합니다.
   - Access-Control-Allow-Credentials: true

**주의**
Access-Control-Allow-Origin 헤더에 모든 곳을 허용한다는 의미인 와일드카드(\*)를 절대 사용할 수 없습니다. 반드시 특정 출처(https://my-app.com)를 정확히 명시해야만 합니다.

#### 4. 커스텀 헤더와 Preflight

쿠키 대신 **URL 파라미터로 받은 세션 ID를 커스텀 HTTP 헤더(X-Session-Id 등)에 담아 보내는 방식**를 가정해봅시다.
이 방식은 쿠키의 자동 전송 정책을 피할 수 있어 유용하지만, 브라우저가 **Preflight=예비 요청**이라는 추가 절차를 수행하게 만듭니다.

**Preflight 요청이란?**
브라우저가 실제 요청(Main Request)을 보내기 전에, **서버가 해당 요청을 안전하게 처리할 수 있는지 미리 확인**하는 HTTP OPTIONS 메서드 요청.

preflight 요청은 언제 일어날까요?

- application/json이나 application/gzip 같은 특수한 Content-Type을 사용할 때
- X-Session-Id 같이 표준이 아닌 커스텀 헤더를 보낼 때
- PUT, DELETE, PATCH 같은 메서드를 사용할 때

서버는 이 Preflight 요청에 대해 Access-Control-Allow-Headers 등의 헤더를 담아 **그 헤더와 메서드는 사용해도 좋아**라고 허락해 주어야 합니다.

### 작동 방식

#### 크로스 오리진 요청 시나리오

```
1. 브라우저에서 fetch 요청 발생
   ├─> Origin: https://app.example.com
   └─> Target: https://api.example.com

2. 브라우저가 요청을 검사
   ├─> 단순 요청(Simple Request)인가?
   │   ├─> GET/POST/HEAD + 표준 헤더만 사용
   │   └─> Content-Type: application/x-www-form-urlencoded, multipart/form-data, text/plain
   │
   └─> 복잡한 요청(Preflighted Request)인가?
       ├─> PUT/DELETE/PATCH 메서드
       ├─> 커스텀 헤더 (X-Session-Id 등)
       └─> Content-Type: application/json, application/gzip 등

3. Preflight 요청 (복잡한 요청인 경우)
   OPTIONS /api/data
   Origin: https://app.example.com
   Access-Control-Request-Method: POST
   Access-Control-Request-Headers: X-Session-Id

4. 서버 응답
   Access-Control-Allow-Origin: https://app.example.com
   Access-Control-Allow-Methods: POST
   Access-Control-Allow-Headers: X-Session-Id

5. 실제 요청 전송 (Preflight 성공 시)
   POST /api/data
   Origin: https://app.example.com
   X-Session-Id: abc123
```

### 예제 코드

#### SDK에서 커스텀 헤더로 전송

```typescript
// apps/sdk/src/index.ts
const { sessionId, missionId } = getIdsFromUrl();

fetch('http://localhost:3000/sdk/replay_logs', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/gzip',
    'X-Session-Id': sessionId || '',
    'X-Mission-Id': missionId || '',
  },
  body: compressedData,
});
```

#### 서버에서 CORS 설정

```typescript
// apps/server/src/main.ts
app.enableCors({
  origin: ['http://localhost:8080', 'http://localhost:5173'],
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'X-Session-Id', 'X-Mission-Id'],
  credentials: true, // 쿠키 허용 (현재는 미사용)
});
```

#### 헤더와 쿠키 모두 지원하는 Controller

```typescript
// apps/server/src/domain/sdk/sdk.controller.ts
@Post('/replay_logs')
async uploadReplayLogs(
  @Headers('x-session-id') headerSessionId: string,
  @Headers('x-mission-id') headerMissionId: string,
  @Cookies('session_id') cookieSessionId: string,
  @Cookies('mission_id') cookieMissionId: string,
  @Req() req: Request,
) {
  // 헤더 우선, 없으면 쿠키 사용 (하위 호환성)
  const sessionId = headerSessionId || cookieSessionId;
  const missionId = headerMissionId || cookieMissionId;

  return this.sdkService.saveReplayLog(sessionId, missionId, req);
}
```

---

## 💡 적용 사례

### 프로젝트: iframe 기반 사용자 테스트 시스템

#### 1. 데이터 흐름

```
localhost:8080 (Next.js)
    ├─> Middleware: session_id 쿠키 발급
    └─> ProductFrame: 쿠키 읽어 iframe URL 생성
           ↓
localhost:5173 (방방 클라이언트 - iframe)
    └─> SDK: URL 파라미터에서 session_id 추출
           ↓
           fetch with X-Session-Id header
           ↓
localhost:3000 (NestJS)
    └─> CORS 허용 + 헤더에서 session_id 읽기
```

#### 2. 핵심 구현

**URL 파라미터 방식 선택 이유**:
- 쿠키는 `localhost:8080` 도메인에만 속하므로 `localhost:5173`의 iframe에서 접근 불가
- `credentials: 'include'` 사용 시 `Access-Control-Allow-Origin: *` 사용 불가 (보안상 특정 origin 명시 필요)
- URL 파라미터 → 커스텀 헤더 방식으로 크로스 오리진 문제 우회

**적용 위치**:
- `apps/client/src/components/test/ProductFrame.tsx:96-104` - iframe URL 생성
- `apps/sdk/src/index.ts` - URL 파라미터 읽어 헤더로 전송
- `apps/server/src/domain/sdk/sdk.controller.ts:127-140` - 헤더/쿠키 모두 지원
- `apps/server/src/main.ts` - CORS 설정

**결과**:
- ✅ 크로스 오리진 환경에서 세션 정보 정상 전달
- ✅ Preflight 요청 성공 (OPTIONS → POST)
- ✅ 로그 파일 정상 저장 (`uploads/replay_log/{session_id}/{mission_id}/`)

---

## ✅ 배운 점

1. **Same-Origin Policy의 엄격함**
   - 프로토콜, 호스트, 포트 중 하나라도 다르면 Cross-Origin으로 간주
   - 쿠키는 발급된 도메인에만 속하므로 iframe 간 자동 공유 불가

2. **쿠키 vs 커스텀 헤더 트레이드오프**
   - 쿠키: 자동 전송, 하지만 Same-Origin 제약 + `credentials: 'include'` 필요
   - 커스텀 헤더: 크로스 오리진에서도 자유롭게 사용 가능, 하지만 Preflight 발생

3. **Preflight 최적화 고려**
   - 커스텀 헤더나 `application/json` 사용 시 매번 OPTIONS 요청 발생
   - 서버에서 `Access-Control-Max-Age` 설정으로 Preflight 결과 캐싱 가능

4. **유연한 설계의 중요성**
   - 헤더와 쿠키 모두 지원하는 컨트롤러 설계로 향후 Same-Origin 환경에서도 대응 가능
   - 현재는 크로스 오리진 환경이지만, 추후 도메인 통합 시에도 코드 수정 최소화

## 🔗 참고 자료

- [MDN - Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [MDN - CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [MDN - Preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request)

---

## 📝 변경 이력

| 날짜       | 작성자                                  | 변경 내용 |
| ---------- | --------------------------------------- | --------- |
| 2025-12-18 | [@jamjam94](https://github.com/jamjam94) | 최초 작성 |
