# API 명세서

## 개요

UTMate(가칭) 사용성 테스트 플랫폼 API 명세서입니다.

**Base URL**: `https://api.utmate.com/v1`

**인증 방식**: Bearer Token (JWT)

---

## 목차

- [1. 인증 API](#1-인증-api)
- [2. 사용성 테스트 관리 API](#2-사용성-테스트-관리-api)
- [3. 미션 관리 API](#3-미션-관리-api)
- [4. 테스터 참여 API](#4-테스터-참여-api)
- [5. 세션 데이터 수집 API](#5-세션-데이터-수집-api)
- [6. 결과 분석 API](#6-결과-분석-api)
- [7. SDK API](#7-sdk-api)
- [8. WebSocket API](#8-websocket-api)

---

## 1. 인증 API

### 1.1 회원가입

```http
POST /auth/signup
```

**Request Body**

```json
{
  "email": "user@example.com",
  "password": "password123!",
  "name": "홍길동",
  "role": "OWNER" // "OWNER" | "TESTER"
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid-user-id",
      "email": "user@example.com",
      "name": "홍길동",
      "role": "OWNER",
      "createdAt": "2025-12-16T00:00:00.000Z"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 1.2 로그인

```http
POST /auth/login
```

**Request Body**

```json
{
  "email": "user@example.com",
  "password": "password123!"
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid-user-id",
      "email": "user@example.com",
      "name": "홍길동",
      "role": "OWNER"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 1.3 토큰 갱신

```http
POST /auth/refresh
```

**Request Body**

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 1.4 로그아웃

```http
POST /auth/logout
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "message": "로그아웃되었습니다"
}
```

---

## 2. 사용성 테스트 관리 API

### 2.1 테스트 생성

```http
POST /tests
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "title": "회원가입 플로우 사용성 테스트",
  "description": "신규 회원가입 플로우의 사용성을 검증합니다",
  "targetUrl": "https://example.com/signup",
  "estimatedDuration": 10,
  "targetPersona": {
    "ageRange": "20-29",
    "occupation": ["대학생", "직장인"],
    "interests": ["IT", "스타트업"]
  },
  "requiredParticipants": 10,
  "missions": [
    {
      "order": 1,
      "title": "회원가입 페이지 접근",
      "description": "메인 페이지에서 회원가입 버튼을 찾아 클릭하세요",
      "successCriteria": {
        "type": "URL_CHANGE",
        "value": "/signup"
      }
    },
    {
      "order": 2,
      "title": "회원 정보 입력",
      "description": "이메일, 비밀번호, 이름을 입력하고 가입하기 버튼을 클릭하세요",
      "successCriteria": {
        "type": "ELEMENT_CLICK",
        "selector": "button[type='submit']"
      }
    }
  ]
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "data": {
    "test": {
      "id": "uuid-test-id",
      "title": "회원가입 플로우 사용성 테스트",
      "description": "신규 회원가입 플로우의 사용성을 검증합니다",
      "targetUrl": "https://example.com/signup",
      "status": "DRAFT",
      "ownerId": "uuid-user-id",
      "sdkKey": "sdk_key_xxxxxxxxxxxxx",
      "inviteLink": "https://utmate.com/test/uuid-test-id",
      "estimatedDuration": 10,
      "targetPersona": {
        "ageRange": "20-29",
        "occupation": ["대학생", "직장인"],
        "interests": ["IT", "스타트업"]
      },
      "requiredParticipants": 10,
      "createdAt": "2025-12-16T00:00:00.000Z",
      "updatedAt": "2025-12-16T00:00:00.000Z"
    },
    "missions": [
      {
        "id": "uuid-mission-1",
        "testId": "uuid-test-id",
        "order": 1,
        "title": "회원가입 페이지 접근",
        "description": "메인 페이지에서 회원가입 버튼을 찾아 클릭하세요",
        "successCriteria": {
          "type": "URL_CHANGE",
          "value": "/signup"
        }
      }
    ]
  }
}
```

### 2.2 테스트 목록 조회

```http
GET /tests?page=1&limit=10&status=ACTIVE
Authorization: Bearer {accessToken}
```

**Query Parameters**

| 파라미터 | 타입   | 필수 | 설명                                        |
| -------- | ------ | ---- | ------------------------------------------- |
| page     | number | X    | 페이지 번호 (기본값: 1)                     |
| limit    | number | X    | 페이지당 항목 수 (기본값: 10, 최대: 50)     |
| status   | string | X    | 테스트 상태 (DRAFT/ACTIVE/PAUSED/COMPLETED) |

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "tests": [
      {
        "id": "uuid-test-id",
        "title": "회원가입 플로우 사용성 테스트",
        "status": "ACTIVE",
        "targetUrl": "https://example.com/signup",
        "estimatedDuration": 10,
        "requiredParticipants": 10,
        "completedParticipants": 3,
        "createdAt": "2025-12-16T00:00:00.000Z",
        "updatedAt": "2025-12-16T00:00:00.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 25,
      "totalPages": 3
    }
  }
}
```

### 2.3 테스트 상세 조회

```http
GET /tests/{testId}
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "test": {
      "id": "uuid-test-id",
      "title": "회원가입 플로우 사용성 테스트",
      "description": "신규 회원가입 플로우의 사용성을 검증합니다",
      "targetUrl": "https://example.com/signup",
      "status": "ACTIVE",
      "ownerId": "uuid-user-id",
      "sdkKey": "sdk_key_xxxxxxxxxxxxx",
      "inviteLink": "https://utmate.com/test/uuid-test-id",
      "estimatedDuration": 10,
      "targetPersona": {
        "ageRange": "20-29",
        "occupation": ["대학생", "직장인"],
        "interests": ["IT", "스타트업"]
      },
      "requiredParticipants": 10,
      "completedParticipants": 3,
      "createdAt": "2025-12-16T00:00:00.000Z",
      "updatedAt": "2025-12-16T00:00:00.000Z"
    },
    "missions": [
      {
        "id": "uuid-mission-1",
        "order": 1,
        "title": "회원가입 페이지 접근",
        "description": "메인 페이지에서 회원가입 버튼을 찾아 클릭하세요",
        "successCriteria": {
          "type": "URL_CHANGE",
          "value": "/signup"
        }
      }
    ]
  }
}
```

### 2.4 테스트 수정

```http
PATCH /tests/{testId}
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "title": "수정된 테스트 제목",
  "description": "수정된 설명",
  "status": "ACTIVE"
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "test": {
      "id": "uuid-test-id",
      "title": "수정된 테스트 제목",
      "description": "수정된 설명",
      "status": "ACTIVE",
      "updatedAt": "2025-12-16T01:00:00.000Z"
    }
  }
}
```

### 2.5 테스트 상태 변경

```http
PATCH /tests/{testId}/status
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "status": "ACTIVE" // "DRAFT" | "ACTIVE" | "PAUSED" | "COMPLETED"
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "test": {
      "id": "uuid-test-id",
      "status": "ACTIVE",
      "updatedAt": "2025-12-16T01:00:00.000Z"
    }
  }
}
```

### 2.6 테스트 삭제

```http
DELETE /tests/{testId}
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "message": "테스트가 삭제되었습니다"
}
```

---

## 3. 미션 관리 API

### 3.1 미션 추가

```http
POST /tests/{testId}/missions
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "order": 3,
  "title": "프로필 사진 업로드",
  "description": "프로필 사진을 선택하고 업로드하세요",
  "successCriteria": {
    "type": "ELEMENT_CLICK",
    "selector": "button.upload-complete"
  }
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "data": {
    "mission": {
      "id": "uuid-mission-3",
      "testId": "uuid-test-id",
      "order": 3,
      "title": "프로필 사진 업로드",
      "description": "프로필 사진을 선택하고 업로드하세요",
      "successCriteria": {
        "type": "ELEMENT_CLICK",
        "selector": "button.upload-complete"
      },
      "createdAt": "2025-12-16T00:00:00.000Z"
    }
  }
}
```

### 3.2 미션 수정

```http
PATCH /tests/{testId}/missions/{missionId}
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "title": "수정된 미션 제목",
  "description": "수정된 미션 설명"
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "mission": {
      "id": "uuid-mission-3",
      "title": "수정된 미션 제목",
      "description": "수정된 미션 설명",
      "updatedAt": "2025-12-16T01:00:00.000Z"
    }
  }
}
```

### 3.3 미션 삭제

```http
DELETE /tests/{testId}/missions/{missionId}
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "message": "미션이 삭제되었습니다"
}
```

---

## 4. 테스터 참여 API

### 4.1 테스트 참여 (게스트)

```http
POST /participate/guest
```

**Request Body**

```json
{
  "testId": "uuid-test-id",
  "guestInfo": {
    "age": 25,
    "gender": "MALE",
    "occupation": "대학생"
  }
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid-session-id",
      "testId": "uuid-test-id",
      "userId": null,
      "guestInfo": {
        "age": 25,
        "gender": "MALE",
        "occupation": "대학생"
      },
      "status": "IN_PROGRESS",
      "startedAt": "2025-12-16T00:00:00.000Z"
    }
  }
}
```

### 4.2 테스트 참여 (로그인 사용자)

```http
POST /participate
Authorization: Bearer {accessToken}
```

**Request Body**

```json
{
  "testId": "uuid-test-id"
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid-session-id",
      "testId": "uuid-test-id",
      "userId": "uuid-user-id",
      "status": "IN_PROGRESS",
      "startedAt": "2025-12-16T00:00:00.000Z"
    }
  }
}
```

### 4.3 미션 완료 처리

```http
POST /sessions/{sessionId}/missions/{missionId}/complete
```

**Request Body**

```json
{
  "success": true,
  "feedback": "쉽게 찾을 수 있었습니다",
  "duration": 15
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "missionResult": {
      "id": "uuid-mission-result-id",
      "sessionId": "uuid-session-id",
      "missionId": "uuid-mission-1",
      "success": true,
      "feedback": "쉽게 찾을 수 있었습니다",
      "duration": 15,
      "completedAt": "2025-12-16T00:00:15.000Z"
    }
  }
}
```

### 4.4 테스트 포기

```http
POST /sessions/{sessionId}/abandon
```

**Request Body**

```json
{
  "reason": "미션이 너무 어려워요",
  "lastCompletedMissionId": "uuid-mission-1"
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid-session-id",
      "status": "ABANDONED",
      "abandonedAt": "2025-12-16T00:05:00.000Z"
    }
  }
}
```

### 4.5 테스트 완료

```http
POST /sessions/{sessionId}/complete
```

**Request Body**

```json
{
  "overallFeedback": "전반적으로 사용하기 쉬웠습니다",
  "rating": 4
}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid-session-id",
      "status": "COMPLETED",
      "overallFeedback": "전반적으로 사용하기 쉬웠습니다",
      "rating": 4,
      "completedAt": "2025-12-16T00:10:00.000Z",
      "totalDuration": 600
    }
  }
}
```

---

## 5. 세션 데이터 수집 API

### 5.1 이벤트 배치 전송 (HTTP 방식)

```http
POST /sessions/{sessionId}/events
```

**Request Body**

```json
{
  "events": [
    {
      "type": 4,
      "timestamp": 1702648523456,
      "data": {
        "href": "https://example.com",
        "width": 1920,
        "height": 1080
      }
    },
    {
      "type": 3,
      "timestamp": 1702648524456,
      "data": {
        "source": 2,
        "type": 1,
        "id": 42,
        "x": 315,
        "y": 167
      }
    }
  ]
}
```

**Response (201 Created)**

```json
{
  "success": true,
  "message": "이벤트가 저장되었습니다",
  "data": {
    "eventCount": 2
  }
}
```

---

## 6. 결과 분석 API

### 6.1 테스트 전체 통계 조회

```http
GET /tests/{testId}/statistics
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "statistics": {
      "testId": "uuid-test-id",
      "totalParticipants": 10,
      "completedParticipants": 7,
      "abandonedParticipants": 3,
      "completionRate": 70,
      "averageDuration": 540,
      "missionStatistics": [
        {
          "missionId": "uuid-mission-1",
          "missionTitle": "회원가입 페이지 접근",
          "successCount": 9,
          "failCount": 1,
          "successRate": 90,
          "averageDuration": 12
        },
        {
          "missionId": "uuid-mission-2",
          "missionTitle": "회원 정보 입력",
          "successCount": 7,
          "failCount": 3,
          "successRate": 70,
          "averageDuration": 45
        }
      ]
    }
  }
}
```

### 6.2 세션 목록 조회

```http
GET /tests/{testId}/sessions?page=1&limit=10&status=COMPLETED
Authorization: Bearer {accessToken}
```

**Query Parameters**

| 파라미터 | 타입   | 필수 | 설명                                          |
| -------- | ------ | ---- | --------------------------------------------- |
| page     | number | X    | 페이지 번호 (기본값: 1)                       |
| limit    | number | X    | 페이지당 항목 수 (기본값: 10)                 |
| status   | string | X    | 세션 상태 (IN_PROGRESS/COMPLETED/ABANDONED)   |

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "uuid-session-id",
        "testId": "uuid-test-id",
        "userId": "uuid-user-id",
        "status": "COMPLETED",
        "startedAt": "2025-12-16T00:00:00.000Z",
        "completedAt": "2025-12-16T00:10:00.000Z",
        "totalDuration": 600,
        "completedMissions": 5,
        "totalMissions": 5,
        "rating": 4
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 10,
      "totalPages": 1
    }
  }
}
```

### 6.3 개별 세션 상세 조회

```http
GET /sessions/{sessionId}
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "uuid-session-id",
      "testId": "uuid-test-id",
      "userId": "uuid-user-id",
      "status": "COMPLETED",
      "startedAt": "2025-12-16T00:00:00.000Z",
      "completedAt": "2025-12-16T00:10:00.000Z",
      "totalDuration": 600,
      "overallFeedback": "전반적으로 사용하기 쉬웠습니다",
      "rating": 4,
      "missionResults": [
        {
          "missionId": "uuid-mission-1",
          "missionTitle": "회원가입 페이지 접근",
          "success": true,
          "feedback": "쉽게 찾을 수 있었습니다",
          "duration": 15,
          "completedAt": "2025-12-16T00:00:15.000Z"
        }
      ]
    }
  }
}
```

### 6.4 세션 리플레이 데이터 조회

```http
GET /sessions/{sessionId}/replay
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "replayUrl": "https://cdn.utmate.com/sessions/uuid-session-id/replay.json",
    "events": [
      {
        "type": 4,
        "timestamp": 1702648523456,
        "data": {
          "href": "https://example.com",
          "width": 1920,
          "height": 1080
        }
      }
    ]
  }
}
```

### 6.5 히트맵 데이터 조회

```http
GET /tests/{testId}/heatmap
Authorization: Bearer {accessToken}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "heatmap": {
      "testId": "uuid-test-id",
      "clicks": [
        {
          "x": 315,
          "y": 167,
          "count": 23,
          "element": "button.signup"
        },
        {
          "x": 420,
          "y": 200,
          "count": 15,
          "element": "input.email"
        }
      ],
      "scrollDepth": {
        "0-25": 100,
        "25-50": 85,
        "50-75": 60,
        "75-100": 30
      }
    }
  }
}
```

---

## 7. SDK API

### 7.1 SDK 설정 조회

```http
GET /sdk/config/{sdkKey}
```

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "testId": "uuid-test-id",
    "wsEndpoint": "wss://ws.utmate.com",
    "missions": [
      {
        "id": "uuid-mission-1",
        "order": 1,
        "title": "회원가입 페이지 접근",
        "description": "메인 페이지에서 회원가입 버튼을 찾아 클릭하세요",
        "successCriteria": {
          "type": "URL_CHANGE",
          "value": "/signup"
        }
      }
    ]
  }
}
```

---

## 8. WebSocket API

### 8.1 WebSocket 연결

```
wss://ws.utmate.com/sessions/{sessionId}
```

**연결 헤더**

```
Authorization: Bearer {accessToken}
```

**쿼리 파라미터**

```
?test_id={testId}&mission_id={missionId}&session_id={sessionId}
```

### 8.2 이벤트 전송 (Client → Server)

**메시지 형식**

```json
{
  "type": "EVENT",
  "data": {
    "type": 3,
    "timestamp": 1702648524456,
    "data": {
      "source": 2,
      "type": 1,
      "id": 42,
      "x": 315,
      "y": 167
    }
  }
}
```

### 8.3 미션 완료 알림 (Server → Client)

**메시지 형식**

```json
{
  "type": "MISSION_COMPLETE",
  "data": {
    "missionId": "uuid-mission-1",
    "nextMissionId": "uuid-mission-2",
    "message": "미션을 완료했습니다!"
  }
}
```

### 8.4 세션 종료 알림 (Server → Client)

**메시지 형식**

```json
{
  "type": "SESSION_END",
  "data": {
    "reason": "TIMEOUT",
    "message": "세션이 종료되었습니다"
  }
}
```

### 8.5 연결 종료 감지

서버는 WebSocket 연결이 끊긴 후 30초 대기합니다.
30초 내에 재연결하지 않으면 세션을 종료 처리합니다.

---

## 공통 응답 형식

### 성공 응답

```json
{
  "success": true,
  "data": {
    // 응답 데이터
  }
}
```

### 에러 응답

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지",
    "details": {
      // 추가 에러 정보
    }
  }
}
```

### HTTP 상태 코드

| 상태 코드 | 설명                        |
| --------- | --------------------------- |
| 200       | 성공                        |
| 201       | 생성 성공                   |
| 400       | 잘못된 요청                 |
| 401       | 인증 실패                   |
| 403       | 권한 없음                   |
| 404       | 리소스를 찾을 수 없음       |
| 409       | 리소스 충돌                 |
| 422       | 유효성 검증 실패            |
| 500       | 서버 내부 오류              |

### 에러 코드

| 에러 코드                 | 설명                        |
| ------------------------- | --------------------------- |
| INVALID_CREDENTIALS       | 잘못된 인증 정보            |
| TOKEN_EXPIRED             | 토큰 만료                   |
| UNAUTHORIZED              | 인증되지 않음               |
| FORBIDDEN                 | 접근 권한 없음              |
| NOT_FOUND                 | 리소스를 찾을 수 없음       |
| VALIDATION_ERROR          | 유효성 검증 실패            |
| TEST_NOT_ACTIVE           | 활성화되지 않은 테스트      |
| SESSION_EXPIRED           | 세션 만료                   |
| PARTICIPANT_LIMIT_REACHED | 참여자 수 제한 도달         |
| INTERNAL_ERROR            | 서버 내부 오류              |

---

## 데이터 모델

### User

```typescript
{
  id: string;              // UUID
  email: string;
  name: string;
  role: "OWNER" | "TESTER";
  createdAt: Date;
  updatedAt: Date;
}
```

### Test

```typescript
{
  id: string;              // UUID
  title: string;
  description: string;
  targetUrl: string;
  status: "DRAFT" | "ACTIVE" | "PAUSED" | "COMPLETED";
  ownerId: string;         // User ID
  sdkKey: string;
  inviteLink: string;
  estimatedDuration: number; // 분 단위
  targetPersona: {
    ageRange: string;
    occupation: string[];
    interests: string[];
  };
  requiredParticipants: number;
  completedParticipants: number;
  createdAt: Date;
  updatedAt: Date;
}
```

### Mission

```typescript
{
  id: string;              // UUID
  testId: string;
  order: number;
  title: string;
  description: string;
  successCriteria: {
    type: "URL_CHANGE" | "ELEMENT_CLICK" | "FORM_SUBMIT" | "CUSTOM";
    value?: string;
    selector?: string;
  };
  createdAt: Date;
  updatedAt: Date;
}
```

### Session

```typescript
{
  id: string;              // UUID
  testId: string;
  userId: string | null;   // null for guest
  guestInfo?: {
    age: number;
    gender: "MALE" | "FEMALE" | "OTHER";
    occupation: string;
  };
  status: "IN_PROGRESS" | "COMPLETED" | "ABANDONED";
  startedAt: Date;
  completedAt?: Date;
  abandonedAt?: Date;
  totalDuration: number;   // 초 단위
  overallFeedback?: string;
  rating?: number;         // 1-5
}
```

### MissionResult

```typescript
{
  id: string;              // UUID
  sessionId: string;
  missionId: string;
  success: boolean;
  feedback?: string;
  duration: number;        // 초 단위
  completedAt: Date;
}
```

### Event (rrweb)

```typescript
{
  type: number;            // rrweb 이벤트 타입
  timestamp: number;       // Unix timestamp (ms)
  data: any;               // rrweb 이벤트 데이터
}
```

---

## 변경 이력

| 날짜       | 버전  | 작성자 | 변경 내용       |
| ---------- | ----- | ------ | --------------- |
| 2025-12-16 | 1.0.0 | 김재민 | 초안 작성       |
