# 회의록 | 2025-12-16 API 설계 및 구현 계획

## 📋 회의 정보

| 항목     | 내용                              |
| -------- | --------------------------------- |
| **일시** | 2025년 12월 16일                  |
| **참석** | 김재민, 이용우, 채문성            |
| **주제** | API 설계 상세화 및 구현 작업 분배 |

---

## 🎯 회의 목표

1. API 명세서 상세 설계
2. 게스트 사용자 처리 방식 결정
3. 쿠키 vs 쿼리 파라미터 결정
4. 데이터 압축 및 전송 방식 확정
5. 개발 작업 최종 분배

---

## 💡 주요 결정 사항

### 1. 게스트 사용자 처리 방식

#### 최종 결정: USER 테이블 통합 방식

**방안 검토**:

1. ~~GUEST 테이블 분리~~ (관리 복잡도 증가)
2. ~~TEST_SESSION에 역정규화~~ (데이터 정합성 문제)
3. **USER 테이블에 통합** ✅ (채택)

**통합 방식 상세**:

```
USER 테이블:
- ID: Integer (PK)
- EMAIL: String
- IS_GUEST: Boolean (게스트 여부 플래그)
- FINGERPRINT: String (게스트 식별용, NULLABLE)
- PROVIDER: Enum (NULLABLE - 게스트는 NULL)
- PROVIDER_ID: String (NULLABLE - 게스트는 NULL)
```

**장점**:

- TEST_SESSION이 항상 USER_ID만 참조 (NULL 불필요)
- 게스트 → 회원 전환 시 IS_GUEST 플래그만 변경
- 데이터 조회 시 JOIN 불필요
- 관리 로직 단순화

**단점**:

- USER 테이블에 게스트 데이터 누적 (데이터 오염)
- 게스트가 많아지면 테이블 무거워짐

**해결 방안**:

- 주기적인 게스트 데이터 정리 (Soft Delete)
- TEST_SESSION 삭제 시 게스트도 함께 삭제

#### Fingerprint JS 도입

**라이브러리**: [Fingerprint JS](https://github.com/fingerprintjs/fingerprintjs)

**목적**:

- 비로그인 사용자의 중복 참여 방지
- 동일 브라우저 환경 식별

**작동 방식**:

```
브라우저 정보 수집:
- User Agent
- Screen Resolution
- Canvas Fingerprint
- WebGL Fingerprint
- Audio Context
- Timezone
- Language
- Fonts
등을 조합하여 고유 해시값 생성
```

**제한사항**:

- PC방 등 공용 PC에서 문제 가능
- 다른 기기에서는 중복 참여 가능
- 브라우저 설정 변경 시 다른 사용자로 인식

**MVP 단계 결정**:

- Fingerprint는 **향후 확장 기능**으로 보류
- 현재는 링크 관리로 중복 참여 방지
- 게스트 정보(나이, 성별, 직업) 입력은 **제외**

---

### 2. 쿠키 vs 쿼리 파라미터

#### 최종 결정: 쿠키 사용 ✅

**결정 근거**:

```javascript
// SendBeacon은 자동으로 쿠키 포함
navigator.sendBeacon(url, data);
// withCredentials: true 옵션이 기본값
```

**Cross-Origin 쿠키 설정**:

```javascript
// 백엔드에서 쿠키 발급 시
Set-Cookie: session_id=xxx; SameSite=None; Secure; HttpOnly
Set-Cookie: mission_id=xxx; SameSite=None; Secure
```

**쿠키 설정**:

- `SameSite=None`: 크로스 도메인 전송 허용
- `Secure`: HTTPS에서만 전송
- `HttpOnly`: JavaScript 접근 차단 (선택적)

**CSRF 대응**:

- 현재는 로그인 토큰이 아니므로 위험도 낮음
- 추후 로그인 구현 시 CSRF 토큰 추가 검토

**세션 스토리지 병행**:

```javascript
// SDK 초기화 시
const sessionId = getCookie('session_id') || sessionStorage.getItem('session_id');
const missionId = getCookie('mission_id') || sessionStorage.getItem('mission_id');

// URL에서 읽어서 저장
if (queryParams.session_id) {
  sessionStorage.setItem('session_id', queryParams.session_id);
}
```

**목적**: MPA 환경에서 URL 파라미터 손실 대비

---

### 3. API 엔드포인트 설계

#### RESTful 설계 원칙 적용

**변경 전**:

```
POST /sessions/{sessionId}/missions/{missionId}/complete
POST /sessions/{sessionId}/skip
POST /sessions/{sessionId}/complete
```

**변경 후**:

```
PATCH /sessions  (쿠키로 session_id 전달)
  - body: { action: "skip", feedback: "..." }
  - body: { action: "complete", rating: 4, feedback: "..." }

POST /missions/{missionId}/results  (쿠키로 session_id 전달)
  - body: { success: true, feedback: "...", duration: 15 }
```

**최종 API 목록**:

| 엔드포인트                      | 메서드 | 설명                        | 쿠키                   |
| ------------------------------- | ------ | --------------------------- | ---------------------- |
| `/sessions`                     | PATCH  | 세션 상태 변경 (완료/포기)  | session_id             |
| `/missions/{missionId}/results` | POST   | 미션 결과 등록              | session_id             |
| `/sdk/replay_logs`              | POST   | 리플레이 로그 전송          | session_id, mission_id |
| `/tests/{testId}/statistics`    | GET    | 테스트 통계 조회            | -                      |
| `/tests/{testId}/sessions`      | GET    | 세션 목록 조회              | -                      |
| `/sessions/{sessionId}`         | GET    | 세션 상세 조회 (RRWeb 포함) | -                      |

---

### 4. 데이터 압축 및 전송

#### GZip 압축 사용

**압축 방식**:

```javascript
// 프론트엔드 (SDK)
import pako from 'pako'; // 수십 KB의 경량 라이브러리

const compressedData = pako.gzip(JSON.stringify(events));

fetch('/sdk/replay_logs', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Content-Encoding': 'gzip',
  },
  body: compressedData,
});
```

**백엔드 처리**:

```typescript
// NestJS - 자동으로 압축 해제
// Content-Encoding: gzip 헤더가 있으면 미들웨어가 처리

// 파일 시스템에 압축된 상태로 저장
fs.writeFileSync(`logs/${sessionId}/${timestamp}.gz`, compressedData);
```

**조회 시**:

```javascript
// 프론트엔드
const responses = await Promise.all(logUrls.map((url) => fetch(url)));

const decompressedLogs = await Promise.all(
  responses.map(async (res) => {
    const buffer = await res.arrayBuffer();
    const decompressed = pako.ungzip(buffer, { to: 'string' });
    return JSON.parse(decompressed);
  })
);

const allLogs = decompressedLogs.flat();
```

**장점**:

- 전송 데이터 크기 대폭 감소 (약 70-80% 압축)
- 저장 공간 절약
- 브라우저 네이티브 지원

---

### 5. 렌더링 전략

#### Next.js 페이지별 렌더링 방식

**MVP 단계 결정**:

| 페이지             | 렌더링 방식            | 이유                   |
| ------------------ | ---------------------- | ---------------------- |
| 테스트 참여 페이지 | SSG                    | 정적 콘텐츠 (하드코딩) |
| 테스트 수행 페이지 | CSR                    | 실시간 이벤트 수집     |
| 결과 페이지        | **SSR with Streaming** | 통계 계산 오래 걸림    |

**결과 페이지 Streaming 구현**:

```typescript
// app/results/[sessionId]/page.tsx
import { Suspense } from 'react';

export default function ResultPage({ params }) {
  return (
    <div>
      <Suspense fallback={<SessionInfoSkeleton />}>
        <SessionInfo sessionId={params.sessionId} />
      </Suspense>

      <Suspense fallback={<StatisticsSkeleton />}>
        <Statistics sessionId={params.sessionId} />
      </Suspense>

      <Suspense fallback={<ReplayPlayerSkeleton />}>
        <ReplayPlayer sessionId={params.sessionId} />
      </Suspense>
    </div>
  );
}
```

**폼 제출 방식**:

- **Server Action 대신 Client-side Fetch 사용**
- 이유:
  - 백엔드 API 서버가 별도로 존재
  - Next.js를 풀스택으로 사용하지 않음
  - 디버깅 용이
  - 익숙한 방식

---

### 6. TEST_SESSION 테이블 역할 정리

**역할 분석**:

1. 테스트 시작/종료 시간 기록
2. USER/GUEST 연결 허브
3. 동일 세션 내 미션 그룹화
4. 전체 테스트 피드백 및 평점 저장

**상태 관리 방식**:

- ~~TEST_SESSION에 STATUS 컬럼 추가~~ (보류)
- MISSION_RESULT 조회로 진행 상황 파악
- 이유: 데이터 중복 최소화, 단일 진실 공급원

**결론**:

- TEST_SESSION은 현재 구조 유지
- 진행 상황은 MISSION_RESULT에서 계산

---

### 7. API 명세서 최종안

#### MVP 필수 API (스티커 표시)

**1. 미션 결과 등록**

```
POST /missions/{missionId}/results

Headers:
  Cookie: session_id=xxx

Body:
{
  "success": true,
  "feedback": "버튼을 쉽게 찾았습니다",
  "duration": 15
}

Response: 201
{
  "success": true,
  "data": {
    "missionResult": {
      "id": "uuid",
      "sessionId": "uuid",
      "missionId": "uuid",
      "status": "SUCCESS",
      "feedback": "버튼을 쉽게 찾았습니다",
      "duration": 15,
      "completedAt": "2025-12-16T..."
    }
  }
}
```

**2. 세션 상태 변경**

```
PATCH /sessions

Headers:
  Cookie: session_id=xxx

Body (완료):
{
  "action": "complete",
  "overallFeedback": "전반적으로 좋았습니다",
  "rating": 4
}

Body (포기):
{
  "action": "skip",
  "feedback": "미션이 어려웠습니다",
  "lastCompletedMissionId": "uuid"
}

Response: 200
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid",
      "status": "COMPLETED", // or "SKIPPED"
      "completedAt": "2025-12-16T...",
      ...
    }
  }
}
```

**3. 리플레이 로그 전송**

```
POST /sdk/replay_logs

Headers:
  Cookie: session_id=xxx; mission_id=xxx
  Content-Type: application/json
  Content-Encoding: gzip

Body: (gzip compressed binary)
[압축된 RRWeb 이벤트 배열]

Response: 201
{
  "success": true,
  "message": "로그가 저장되었습니다"
}
```

**4. 세션 상세 조회**

```
GET /sessions/{sessionId}

Response: 200
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid",
      "testId": "uuid",
      "userId": "uuid",
      "status": "COMPLETED",
      "startedAt": "...",
      "completedAt": "...",
      "overallFeedback": "...",
      "rating": 4,
      "missionResults": [
        {
          "missionId": "uuid",
          "status": "SUCCESS",
          "feedback": "...",
          "duration": 15
        }
      ],
      "replayLogUrls": [
        "/logs/session-xxx/mission-1.gz",
        "/logs/session-xxx/mission-2.gz"
      ]
    }
  }
}
```

---

## 🚀 기술적 도전 과제

### 1. Cross-Origin 쿠키 전송

**문제**: 다른 도메인에서 우리 API로 요청 시 쿠키 전송

**해결**:

- `SameSite=None; Secure` 설정
- SendBeacon은 기본적으로 쿠키 포함
- CORS `withCredentials` 설정

**CSRF 위험**:

- 현재는 로그인 토큰 아니므로 위험도 낮음
- 향후 로그인 구현 시 CSRF 토큰 추가

### 2. GZip 압축 처리

**브라우저 압축**:

```javascript
import pako from 'pako'; // 경량 라이브러리 (~30KB)
const compressed = pako.gzip(data);
```

**서버 자동 압축 해제**:

- `Content-Encoding: gzip` 헤더로 자동 처리
- NestJS 미들웨어가 자동으로 압축 해제

**파일 저장**:

- 압축된 상태로 파일 시스템에 저장
- 조회 시 프론트엔드에서 압축 해제

### 3. 파일 시스템 기반 로그 관리

**저장 경로 구조**:

```
/uploads
  /logs
    /session-{sessionId}
      /mission-{missionId}-{timestamp}.gz
      /mission-{missionId}-{timestamp}.gz
```

**정적 파일 서빙**:

```typescript
// NestJS
app.useStaticAssets(join(__dirname, '..', 'uploads'), {
  prefix: '/files/',
});
```

**프론트엔드 조회**:

```javascript
const logUrls = session.replayLogUrls; // ['/files/logs/...', ...]
const logs = await Promise.all(
  logUrls.map(async (url) => {
    const res = await fetch(url);
    const buffer = await res.arrayBuffer();
    return pako.ungzip(buffer, { to: 'string' });
  })
);
```

---

## 📌 작업 분배

### 최종 작업 할당

| 담당자 | 작업                        | 이슈 번호 |
| ------ | --------------------------- | --------- |
| 채문성 | SDK 구현 (rrweb, 로그 전송) | #6        |
| 이용우 | 백엔드 API 구현 (NestJS)    | #7        |
| 김재민 | 테스트 페이지 UI (Next.js)  | #5        |

### 작업 범위

#### SDK (#6) - 채문성

- rrweb 레코딩 시작/종료
- GZip 압축 구현
- SendBeacon으로 로그 전송
- 쿠키/세션 스토리지 관리
- 미션 완료 API 호출
- 테스트 완료/포기 API 호출

#### 백엔드 API (#7) - 이용우

- NestJS 프로젝트 초기 설정
- MySQL 연결 및 TypeORM 설정
- 로그 전송 API 구현
- 미션 결과 등록 API
- 세션 상태 변경 API
- 세션 조회 API
- 파일 시스템 저장 및 정적 파일 서빙
- GZip 압축 해제 미들웨어

#### 테스트 페이지 UI (#5) - 김재민

- Next.js 페이지 구조 설계
- 미션 안내 페이지
- 미션 수행 중 UI (진행 상태 표시)
- 미션 완료 피드백 입력 폼
- SDK 스크립트 삽입
- 쿠키 초기화

---

## 🎯 개발 일정

### 마감 기한

- **1차 마감**: 12월 17일 (내일)
- **목표**: 각자 담당 작업 완료 후 PR 생성

### Git 브랜치 전략

```
main
  └── develop
        ├── feature/sdk-implementation
        ├── feature/backend-api
        └── feature/test-page-ui
```

**작업 흐름**:

1. `develop`에서 `feature/{작업명}` 브랜치 생성
2. 작업 완료 후 PR 생성
3. 코드 리뷰 후 `develop`으로 병합
4. 통합 테스트 후 `main`으로 병합

### 테스트 환경

- SDK 테스트: 빌드 후 수동 테스트 페이지에 삽입
- API 테스트: Postman/Thunder Client
- 통합 테스트: 내일 함께 진행

---

## 🔧 환경 설정

### 환경변수

**SDK**:

```javascript
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3000';
```

**백엔드**:

```
# .env
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=password
DATABASE_NAME=utmate

FILE_UPLOAD_PATH=./uploads
```

**프론트엔드**:

```
# .env.local
NEXT_PUBLIC_API_URL=http://localhost:3000
```

---

## 📊 MVP 범위 재확인

### 포함 기능 (스티커 ✅)

1. 테스트 페이지 UI 생성
2. SDK 로그 수집 및 전송
3. 로그 전송 API
4. 미션 결과 등록 API
5. 세션 조회 API
6. 파일 시스템 기반 로그 저장

### 제외 기능

1. 게스트 페르소나 입력 폼
2. Fingerprint JS (중복 참여 방지)
3. TEST_SESSION STATUS 컬럼
4. 테스트 생성 페이지
5. 로그인 기능
6. 통계 고급 분석

---

## 🎉 회의 결과

### 명확해진 사항

1. **쿠키 방식 확정**: `SameSite=None` 설정으로 Cross-Origin 해결
2. **게스트 처리**: USER 테이블 통합, IS_GUEST 플래그
3. **데이터 압축**: GZip 사용, pako 라이브러리
4. **API 설계**: RESTful 원칙, 쿠키로 session_id 전달
5. **렌더링 전략**: CSR + SSR Streaming (결과 페이지)

### 기술 스택 최종 확정

- **프론트엔드**: Next.js 14 (App Router)
- **백엔드**: NestJS + TypeORM + MySQL
- **SDK**: rrweb + pako (GZip)
- **로그 저장**: 파일 시스템 (MVP) → S3 (확장)

### 다음 회의 (12/17 10:00)

- 각자 작업 진행 상황 공유
- 통합 테스트 계획
- 막힌 부분 함께 해결

---

## 변경 이력

| 날짜       | 작성자 | 변경 내용 |
| ---------- | ------ | --------- |
| 2025-12-16 | 김재민 | 초안 작성 |
