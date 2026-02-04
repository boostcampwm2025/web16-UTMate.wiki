# UTMate API Documentation

## Authentication (`/api/auth`)

| 매서드 | 엔드포인트      | 인증         | 설명          |
| ------ | --------------- | ------------ | ------------- |
| GET    | `/auth/github`  | -            | GitHub 로그인 |
| POST   | `/auth/reissue` | RefreshToken | 토큰 재발급   |
| POST   | `/auth/logout`  | AccessToken  | 로그아웃      |

### GitHub OAuth 로그인

> **GET** `/auth/github`

- **설명**: GitHub 로그인 페이지로 리다이렉트
- **인증**: 불필요
- **응답**: GitHub 인증 페이지로 리다이렉트

### GitHub OAuth 콜백

> **GET** `/auth/github/callback`

- **설명**: GitHub 로그인 후 콜백 (자동 처리)
- **인증**: GitHub OAuth Guard
- **응답**:
  - 쿠키 설정: `access_token`, `refresh_token`
  - 리다이렉트: `/workspace` 페이지로 이동

### 토큰 재발급

> **POST** `/auth/reissue`

- **설명**: Refresh Token으로 새로운 Access Token 발급
- **인증**: Refresh Token (쿠키)
- **응답**: 200 OK
  - 응답 본문: 없음
  - 응답 헤더 (쿠키):
    - `Set-Cookie: access_token={accessToken}; HttpOnly; Secure; SameSite=Lax; Path=/`
    - `Set-Cookie: refresh_token={refreshToken}; HttpOnly; Secure; SameSite=Lax; Path=/api/auth/reissue`

### 로그아웃

**POST** `/auth/logout`

- **설명**: 사용자 로그아웃 (토큰 무효화)
- **인증**: Access Token
- **응답**: 200 No Content
- **쿠키 제거**: `access_token`, `refresh_token`

---

## Users (`/api/users`)

| 매서드 | 엔드포인트       | 인증        | 설명          |
| ------ | ---------------- | ----------- | ------------- |
| GET    | `/users`         | AccessToken | 사용자 검색   |
| GET    | `/users/me`      | AccessToken | 프로필 조회   |
| DELETE | `/users/me`      | AccessToken | 프로필 삭제   |
| GET    | `/users/persona` | AccessToken | 페르소나 조회 |
| POST   | `/users/persona` | AccessToken | 페르소나 생성 |
| PUT    | `/users/persona` | AccessToken | 페르소나 수정 |

### 사용자 검색

**GET** `/users`

- **설명**: 사용자명으로 사용자 검색
- **인증**: JWT Access Token (필수)
- **쿼리 파라미터**:
  - `username`: string (검색할 사용자명)
- **응답**: 검색한 사용자 정보
  ```json
  {
    "id": "number",
    "publicId": "string",
    "username": "string",
    "avatarUrl": "string"
  }
  ```

### 프로필 조회

**GET** `/users/me`

- **설명**: 현재 로그인 사용자 프로필 조회
- **인증**: JWT Access Token (필수)
- **응답**:
  ```json
  {
    "id": "number",
    "publicId": "string",
    "username": "string",
    "email": "string",
    "avatarUrl": "string"
  }
  ```

### 프로필 삭제

**DELETE** `/users/me`

- **설명**: 현재 로그인 사용자 계정 삭제
- **인증**: JWT Access Token (필수)
- **응답**: 204 No Content

### 페르소나 조회

**GET** `/users/persona`

- **설명**: 사용자의 페르소나(프로필) 조회
- **인증**: JWT Access Token (필수)
- **응답**:
  ```json
  {
    "gender": "enum",
    "ageGroup": "enum",
    "interests": ["enum"],
    "description": "string"
  }
  ```

### 페르소나 생성

**POST** `/users/persona`

- **설명**: 새로운 페르소나 생성
- **인증**: JWT Access Token (필수)
- **요청 본문**:
  ```json
  {
    "gender": "enum",
    "ageGroup": "enum",
    "interests": ["enum"]
  }
  ```
- **응답**: 생성된 페르소나 정보 (201)

### 페르소나 수정

**PUT** `/users/persona`

- **설명**: 기존 페르소나 수정
- **인증**: JWT Access Token (필수)
- **요청 본문**:
  ```json
  {
    "gender": "enum",
    "ageGroup": "enum",
    "interests": ["enum"]
  }
  ```
- **응답**: 수정된 페르소나 정보 (200)

---

## Tests (`/api/tests`)

| 매서드 | 엔드포인트                                      | 인증        | 설명             |
| ------ | ----------------------------------------------- | ----------- | ---------------- |
| GET    | `/tests`                                        | AccessToken | 내 테스트 조회   |
| GET    | `/tests/search`                                 | -           | 테스트 검색      |
| GET    | `/tests/:id`                                    | 선택        | 테스트 상세 조회 |
| GET    | `/tests/:id/sdkStatus`                          | AccessToken | SDK 상태 조회    |
| POST   | `/tests`                                        | AccessToken | 테스트 생성      |
| PUT    | `/tests/:id`                                    | AccessToken | 테스트 수정      |
| POST   | `/tests/:id/verify-sdk`                         | AccessToken | SDK 검증         |
| POST   | `/tests/:id/status`                             | AccessToken | 테스트 상태 변경 |
| DELETE | `/tests/:id`                                    | AccessToken | 테스트 삭제      |
| POST   | `/tests/:id/participants`                       | 선택        | 테스트 참여      |
| GET    | `/tests/:id/result`                             | AccessToken | 결과 요약 조회   |
| GET    | `/tests/:id/result/participants`                | AccessToken | 참여자 결과 조회 |
| GET    | `/tests/:id/result/missions`                    | AccessToken | 미션 결과 조회   |
| GET    | `/tests/:id/result/mainfeedback`                | AccessToken | 메인 피드백 조회 |
| GET    | `/tests/:id/result/participants/:participantId` | AccessToken | 참여자 상세 조회 |
| POST   | `/tests/:id/members`                            | AccessToken | 멤버 추가        |
| DELETE | `/tests/:id/members/:memberId`                  | AccessToken | 멤버 제거        |

### 내 테스트 조회

**GET** `/tests`

- **설명**: 현재 사용자가 소유한 모든 테스트 조회
- **인증**: JWT Access Token (필수)
- **응답**: 테스트 정보 배열

### 테스트 검색

**GET** `/tests/search`

- **설명**: 공개된 테스트 검색
- **인증**: 불필요
- **쿼리 파라미터**:
  - `keyword`: string (검색어)
  - `gender`: string[] (타겟 성별)
  - `ageRange`: string[] (타겟 연령대)
  - `interests`: string[] (타겟 관심사)
- **응답**: 검색된 테스트 정보 배열

### 테스트 상세 조회

**GET** `/tests/:id`

- **설명**: ID로 특정 테스트 조회
- **인증**: 선택 (회원은 추가 정보 제공)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 테스트 상세 정보

### SDK 설치 상태 조회

**GET** `/tests/:id/sdkStatus`

- **설명**: 테스트에 SDK가 설치되었는지 확인
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**:
  ```json
  {
    "sdkStatus": "boolean"
  }
  ```

### 테스트 생성

**POST** `/tests`

- **설명**: 새로운 테스트 생성
- **인증**: JWT Access Token (필수)
- **요청 본문**:
  ```json
  {
    "title": "string"
  }
  ```
- **응답**:
  ```json
  {
    "testId": "number"
  }
  ```

### 테스트 수정

**PUT** `/tests/:id`

- **설명**: 기존 테스트 정보 수정
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **요청 본문**:
  ```json
  {
    "title": "string",
    "description": "string",
    "url": "string",
    "isPublic": "boolean",
    "targetGenders": ["string"],
    "targetAges": ["string"],
    "targetInterests": ["string"],
    "startDate": "date",
    "endDate": "date"
  }
  ```
- **응답**: 수정된 테스트 정보

### SDK 설치 검증

**POST** `/tests/:id/verify-sdk`

- **설명**: 테스트에 SDK가 올바르게 설치되었는지 검증
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 검증 결과

### 테스트 상태 변경

**POST** `/tests/:id/status`

- **설명**: 테스트 상태 변경 (DRAFT → IN_PROGRESS → COMPLETED 등)
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **요청 본문**:
  ```json
  {
    "status": "DRAFT|IN_PROGRESS|COMPLETED|CANCELLED"
  }
  ```
- **응답**: 업데이트된 테스트 정보

### 테스트 삭제

**DELETE** `/tests/:id`

- **설명**: 테스트 삭제
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 204 No Content

### 테스트 참여

**POST** `/tests/:id/participants`

- **설명**: 사용자가 테스트에 참여
- **인증**: 선택 (회원/비회원 모두 가능)
- **파라미터**:
  - `id`: string (publicId)
- **헤더**:
  - `user-agent`: 자동 수집 (UA 정보)
- **응답**:
  ```json
  {
    "participantId": "number",
    "testId": "number"
  }
  ```

### 결과 요약 조회

**GET** `/tests/:id/result`

- **설명**: 테스트 전체 결과 요약
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 결과 요약 정보

### 참여자 결과 조회

**GET** `/tests/:id/result/participants`

- **설명**: 테스트의 모든 참여자 결과 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 참여자 결과 배열

### 미션 결과 조회

**GET** `/tests/:id/result/missions`

- **설명**: 테스트의 모든 미션 결과 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 미션 결과 배열

### 메인 피드백 조회

**GET** `/tests/:id/result/mainfeedback`

- **설명**: 테스트의 전체 피드백 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 피드백 정보

### 참여자 상세 조회

**GET** `/tests/:id/result/participants/:participantId`

- **설명**: 특정 참여자의 상세 테스트 결과 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
  - `participantId`: string (참여자 publicId)
- **응답**: 참여자 상세 결과

### 멤버 추가

**POST** `/tests/:id/members`

- **설명**: 테스트에 다른 사용자를 협력자로 추가
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **요청 본문**:
  ```json
  {
    "memberId": "string"
  }
  ```
- **응답**: 추가된 멤버 정보

### 멤버 제거

**DELETE** `/tests/:id/members/:memberId`

- **설명**: 테스트에서 협력자 제거
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
  - `memberId`: string (제거할 멤버의 publicId)
- **응답**: 204 No Content

---

## Missions (`/api/missions`)

| 매서드 | 엔드포인트             | 인증        | 설명           |
| ------ | ---------------------- | ----------- | -------------- |
| GET    | `/missions/:id/result` | AccessToken | 미션 결과 조회 |

### 미션 결과 조회

**GET** `/missions/:id/result`

- **설명**: 특정 미션의 결과 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (missionId)
- **응답**: 미션 결과 정보

---

## Participants (`/api/participants`)

| 매서드 | 엔드포인트          | 인증 | 설명             |
| ------ | ------------------- | ---- | ---------------- |
| GET    | `/participants/:id` | -    | 참여자 정보 조회 |
| PATCH  | `/participants/:id` | -    | 테스트 완료      |

### 참여자 정보 조회

**GET** `/participants/:id`

- **설명**: 참여자의 모든 미션 결과 포함하여 조회
- **인증**: 불필요
- **파라미터**:
  - `id`: string (publicId)
- **응답**:
  ```json
  {
    "id": "number",
    "publicId": "string",
    "testId": "number",
    "userType": "REGISTERED|GUEST",
    "userId": "number|null",
    "status": "IN_PROGRESS|COMPLETED|DROP",
    "feedback": "string|null",
    "joinedAt": "date",
    "uaInfo": "object",
    "missionResults": []
  }
  ```

### 테스트 완료

**PATCH** `/participants/:id`

- **설명**: 참여자의 테스트 완료 처리
- **인증**: 불필요
- **파라미터**:
  - `id`: string (publicId)
- **요청 본문**:
  ```json
  {
    "status": "COMPLETED|DROP",
    "feedback": "string"
  }
  ```
- **응답**: 업데이트된 참여자 정보

---

## Mission Results (`/api/mission-results`)

| 매서드 | 엔드포인트                    | 인증        | 설명           |
| ------ | ----------------------------- | ----------- | -------------- |
| GET    | `/mission-results/:id`        | AccessToken | 미션 결과 조회 |
| POST   | `/mission-results/:id/record` | -           | 결과 기록 생성 |
| PATCH  | `/mission-results/:id`        | -           | 결과 업데이트  |

### 미션 결과 상세 조회

**GET** `/mission-results/:id`

- **설명**: 특정 미션 결과의 상세 정보 조회
- **인증**: JWT Access Token (필수)
- **파라미터**:
  - `id`: string (publicId)
- **응답**:
  ```json
  {
    "id": "number",
    "publicId": "string",
    "missionId": "number",
    "participantId": "number",
    "status": "PENDING|IN_PROGRESS|SUCCESS|FAILED",
    "feedback": "string|null",
    "filename": "string|null",
    "duration": "number|null",
    "totalIdleTime": "number|null",
    "rageClickCount": "number|null",
    "mouseThrashingCount": "number|null",
    "analysisData": "object|null",
    "createdAt": "date",
    "updatedAt": "date"
  }
  ```

### 결과 기록 생성

**POST** `/mission-results/:id/record`

- **설명**: 미션 수행 시작 시 결과 기록 생성
- **인증**: 불필요
- **파라미터**:
  - `id`: string (publicId)
- **응답**: 생성된 미션 결과 정보

### 결과 업데이트

**PATCH** `/mission-results/:id`

- **설명**: 미션 수행 완료 시 결과 업데이트
- **인증**: 불필요
- **파라미터**:
  - `id`: string (publicId)
- **요청 본문**:
  ```json
  {
    "status": "SUCCESS|FAILED",
    "feedback": "string|null",
    "filename": "string",
    "duration": "number",
    "totalIdleTime": "number",
    "rageClickCount": "number",
    "mouseThrashingCount": "number",
    "analysisData": "object"
  }
  ```
- **응답**: 업데이트된 미션 결과 정보

---

## SDK (`/api/sdk`)

| 매서드 | 엔드포인트                      | 인증   | 설명        |
| ------ | ------------------------------- | ------ | ----------- |
| POST   | `/sdk/replay_logs`              | Bearer | 로그 업로드 |
| POST   | `/sdk/tests/:testId/verify-sdk` | -      | SDK 검증    |

### 세션 리플레이 로그 업로드

**POST** `/sdk/replay_logs`

- **설명**: 사용자의 테스트 진행 영상 로그 업로드 (클라이언트 SDK에서 호출)
- **인증**: Bearer Token (Authorization 헤더)
- **헤더**:
  - `Authorization`: Bearer {token}
- **요청 본문**: 스트림 형식의 JSONL 데이터
- **응답**: 200 ok

### SDK 설치 인증

**POST** `/sdk/tests/:testId/verify-sdk`

- **설명**: SDK 정상 동작 알림 API
- **인증**: 불필요
- **파라미터**:
  - `testId`: string (publicId)
- **응답**: 200 ok
