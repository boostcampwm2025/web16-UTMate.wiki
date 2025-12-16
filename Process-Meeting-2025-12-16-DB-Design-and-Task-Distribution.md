# 회의록 | 2025-12-16 ERD 설계 및 작업 분배

## 📋 회의 정보

| 항목     | 내용                                      |
| -------- | ----------------------------------------- |
| **일시** | 2025년 12월 16일                          |
| **참석** | 김재민, 김지원, 이용우, 채문성 (3명 진행) |
| **주제** | ERD 설계, API 명세 작성, 작업 분배        |

---

## 🎯 회의 목표

1. 팀원 중도하차 관련 업무 인수인계
2. 인프라 설계 최종 확정
3. ERD 설계 완료
4. API 명세서 작성 계획
5. 개발 태스크 분배

---

## 💡 주요 결정 사항

### 1. 팀원 변동 사항

#### 중도하차 공지

- 1월부터 좋은 소식으로 부스트캠프 중도 하차
- **NCP(네이버 클라우드 플랫폼) 계정 인수인계 필요**
  - 백엔드 담당(용호님)에게 인수인계 예정
  - 운영진 회신 대기 중

#### 3명 체제로 전환

- 6주 남은 상황에서 효율적 개발 필요
- 설계를 명확히 하여 개발 속도 향상 목표

---

### 2. 인프라 설계 최종 확정

#### 로그 저장 방식 변경

**기존 계획**: Redis에 임시 저장 → S3로 이동

**변경된 계획**: MVP에서는 파일 시스템 사용

- **장점**:
  - S3와 거의 동일한 구조로 마이그레이션 용이
  - 인프라 설정 불확실성 제거
  - 빠른 개발 가능
- **구현**:
  - 백엔드 파일 시스템에 로그 파일 저장
  - 정적 파일 서빙 API 추가
  - 프론트엔드에서 파일 경로로 접근
- **향후 확장**: NCP 환경에서 S3로 전환

#### 로그 전송 방식: HTTP (SendBeacon)

**WebSocket에서 HTTP로 변경**

- **SendBeacon 활용**:
  - 브라우저 유휴 시간에 배치 전송
  - 페이지 이탈 시에도 안정적 전송
- **Keep-Alive 연결**:
  - HTTP 연결 유지로 오버헤드 최소화
- **파편화된 저장**:
  - 몇 초마다 인터벌로 HTTP 요청
  - 중간에 이탈해도 데이터 손실 최소화
- **조회 시 처리**:
  - 프론트엔드에서 Promise.all로 병렬 요청
  - 여러 파일 조립하여 완성된 로그 생성
  - S3 URL 직접 제공으로 백엔드 부담 감소

#### Redis 사용 범위

- **세션 관리**: JWT든 Session이든 필수
- **TTL 관리**: Redis에서 자동 만료 처리
- **8GB VM 구성 유지**:
  - Nginx
  - Next.js
  - NestJS
  - Redis

---

### 3. ERD 설계

#### 개념적 설계 → 물리적 설계

**도구**: FigJam (UML 다이어그램)

**설계 단계**:

1. 개념적 설계 (ER 다이어그램)
2. 논리적 설계 (관계 정의)
3. 물리적 설계 (테이블 구조, 컬럼, 타입)

#### 주요 테이블 설계

##### 1. USER (사용자)

```
- ID: Integer (PK)
- EMAIL: String
- PROVIDER: Enum (GOOGLE, GITHUB)
- PROVIDER_ID: String (unique)
- CREATED_AT: Timestamp
- UPDATED_AT: Timestamp
```

**특징**:

- OAuth 기반 로그인 (Google, GitHub)
- 역할 구분 없음 (모든 사용자가 PO와 Tester 역할 가능)
- Soft Delete 미적용 (Hard Delete)

##### 2. USER_PERSONA (타겟 페르소나)

```
- ID: Integer (PK)
- TEST_ID: Integer (FK)
- AGE_RANGE: String
- OCCUPATIONS: JSON
- INTERESTS: JSON
```

**특징**:

- 테스트별 타겟 페르소나 설정
- 동적 확장 가능성 고려 (관심사 등)
- 1:1 관계로 설계

##### 3. TEST (테스트)

```
- ID: Integer (PK)
- OWNER_ID: Integer (FK - USER)
- TITLE: String
- DESCRIPTION: String
- TEST_URL: String
- STATUS: Enum (DRAFT, ACTIVE, PAUSED, COMPLETED)
- SDK_KEY: String (unique)
- INVITE_LINK: String
- ESTIMATED_DURATION: Integer
- REQUIRED_PARTICIPANTS: Integer
- MAX_PARTICIPANTS: Integer
- CREATED_AT: Timestamp
- UPDATED_AT: Timestamp
```

**특징**:

- 테스트 생성자 정보 (OWNER_ID)
- SDK 키 발급 및 관리
- 테스트 상태 관리

##### 4. MISSION (미션)

```
- ID: Integer (PK)
- TEST_ID: Integer (FK)
- ORDER_NUMBER: Integer
- TITLE: String
- DESCRIPTION: String
- SUCCESS_CRITERIA_TYPE: String (URL_CHANGE, BUTTON_CLICK 등)
- SUCCESS_CRITERIA_VALUE: String
- CREATED_AT: Timestamp
```

**특징**:

- 테스트 내 여러 미션 (1:N)
- 성공 기준 타입과 상세값 분리
- 미션 순서 관리

##### 5. TEST_SESSION (테스트 세션)

```
- ID: Integer (PK)
- TEST_ID: Integer (FK)
- USER_ID: Integer (FK, NULLABLE)
- GUEST_ID: Integer (FK, NULLABLE)
- STATUS: Enum (IN_PROGRESS, COMPLETED, SKIPPED)
- STARTED_AT: Timestamp
- COMPLETED_AT: Timestamp (NULLABLE)
- SKIPPED_AT: Timestamp (NULLABLE)
- OVERALL_FEEDBACK: String (NULLABLE)
- RATING: Integer (NULLABLE)
- TOTAL_DURATION: Integer (NULLABLE)
```

**특징**:

- 비로그인 게스트 지원 (GUEST_ID NULLABLE)
- 로그인 사용자 지원 (USER_ID NULLABLE)
- USER_ID와 GUEST_ID 중 하나만 NOT NULL (제약조건)
- 테스트 참여 기록 및 결과 저장

##### 6. GUEST (게스트 참여자)

```
- ID: Integer (PK)
- TEST_SESSION_ID: Integer (FK, 1:1)
- AGE: Integer
- GENDER: Enum
- OCCUPATION: String
```

**특징**:

- 비로그인 사용자 정보 저장
- 세션과 1:1 관계

##### 7. MISSION_RESULT (미션 결과)

```
- ID: Integer (PK)
- TEST_SESSION_ID: Integer (FK)
- MISSION_ID: Integer (FK)
- STATUS: Enum (SUCCESS, FAILED, SKIPPED)
- FEEDBACK: String (NULLABLE)
- DURATION_SECONDS: Integer
- STARTED_AT: Timestamp
- FINISHED_AT: Timestamp
```

**특징**:

- 미션별 수행 결과
- 성공/실패/스킵 상태 관리
- 소요 시간 기록

##### 8. EVENT_LOG (이벤트 로그)

```
- ID: Integer (PK)
- MISSION_RESULT_ID: Integer (FK)
- SESSION_ID: Integer (FK)
- EVENT_TYPE: Integer (rrweb 이벤트 타입)
- TIMESTAMP: BigInt
- DATA: JSON (또는 S3 URL)
- ORDER: Integer (순서 정보)
```

**특징**:

- rrweb 이벤트 데이터 저장
- 미션 결과에 속함 (1:N)
- S3 URL은 저장하지 않고 파일 구조로 유추 가능
  - 정해진 형식으로 파일명 생성
  - S3 LIKE 쿼리로 조회 가능

#### ERD 관계 정리

```
USER (1) ──── (N) TEST
             │
             └─ (1) ──── (1) USER_PERSONA

TEST (1) ──── (N) MISSION

TEST (1) ──── (N) TEST_SESSION
             │
             ├─ (1) ──── (0..1) USER
             └─ (1) ──── (0..1) GUEST

TEST_SESSION (1) ──── (N) MISSION_RESULT

MISSION (1) ──── (N) MISSION_RESULT

MISSION_RESULT (1) ──── (N) EVENT_LOG
```

#### 설계 시 고민했던 점

**1. 게스트 처리 방식**

- USER_ID를 NULLABLE로 하여 비로그인 지원
- GUEST 테이블 별도 분리
- 제약조건: USER_ID와 GUEST_ID 중 정확히 하나만 NOT NULL

**2. 테스트 결과 테이블 필요성**

- 미션 결과만으로 충분히 조회 가능
- 캐싱 역할도 SESSION에서 충분
- **결론**: 별도 테이블 없이 MISSION_RESULT로 처리

**3. 히트맵 데이터 저장**

- 현재는 후순위 기능
- 필요 시 클릭 데이터만 별도 테이블 추가 가능
- SDK와 DB 스키마 변경 필요하므로 향후 확장으로 결정

**4. 로그 URL 저장 여부**

- S3 파일은 정해진 형식으로 저장
- URL 저장하지 않고 필요 시 조합하여 생성
- 클릭 데이터는 히트맵 구현 시 별도 저장 고려

**5. 역할(ROLE) 관리**

- 초기엔 PO/TESTER 역할 구분 검토
- **최종 결정**: 역할 구분 없이 모든 사용자가 양쪽 가능
- OAuth 기반 로그인만 구현

---

### 4. API 명세서 작성 계획

#### 작업 분배

**3가지 작업**:

1. **API 명세서 작성** (김재민 담당)
2. **페이지별 렌더링 방안** (채문성 담당)
3. **SDK 통신 방식 ADR** (이용우 담당)

#### API 명세서 범위

- 당장 SDK에서 사용할 API만 우선 작성
- 로그 전송 API
- 테스트 생성 API (하드코딩이지만 구조 정의)
- 테스트 참여 API (게스트/로그인)
- 미션 완료 API
- 세션 완료/포기 API

#### 페이지별 렌더링 방안

**고려사항**:

- Next.js의 서버/클라이언트 컴포넌트 선택
- SSR vs CSR vs SSG vs Streaming
- 데이터 페칭 위치 (서버 vs 클라이언트)
- 컴포넌트별로 다를 수 있으나 MVP는 페이지별로 단순화

**MVP 테스트 페이지**:

- 하드코딩된 페이지로 SSG 가능
- 정적 생성으로 충분

**환경변수 고려사항**:

- Next.js 서버에서 백엔드 통신 시 URL
- 클라이언트에서 백엔드 통신 시 URL
- Docker 서비스 네임으로 통신 가능 여부 확인 필요

#### SDK 통신 방식 ADR

- HTTP vs WebSocket 비교
- SendBeacon 활용
- Keep-Alive 연결 관리
- 향후 확장 고려사항

---

### 5. 작업 태스크 분배

#### 오늘 작업 목표 (3개 태스크)

**이슈 번호 #5, #6, #7**:

1. **테스트 페이지 UI 생성**
2. **로그 수집 전송 SDK**
3. **로그 전송 API**

#### 추가 작업

- 시간 남으면 ERD, API 명세서 정리
- 환경변수 설정

#### 작업 마감

- 오픈 스테이지(4시) 이후 취합
- 각자 작업 완료 후 공유
- 문서는 GitHub Wiki에 업로드

---

## 🚀 기술적 도전 과제

### 1. 비로그인 게스트 처리

**문제**: 로그인 없이도 테스트 참여 가능해야 함

**해결**:

- TEST_SESSION 테이블에 USER_ID와 GUEST_ID 모두 NULLABLE
- 제약조건으로 둘 중 하나만 NOT NULL 보장
- GUEST 테이블로 비로그인 사용자 정보 별도 관리

### 2. 파일 시스템 기반 로그 저장

**문제**: S3 없이 MVP 구현

**해결**:

- 백엔드 파일 시스템에 업로드 디렉토리 생성
- 정적 파일 서빙 API 추가 (NestJS)
- 프론트엔드에서 파일 URL로 직접 접근
- S3 전환 시 경로만 변경하면 되도록 설계

### 3. ERD 정규화 수준

**고민**: 테스트 결과 테이블 필요 여부

**결정**:

- MISSION_RESULT만으로 충분
- SESSION에 전체 결과 정보 저장
- 불필요한 중간 테이블 제거로 복잡도 감소

### 4. rrweb 데이터 관리

**저장 위치**: EVENT_LOG 테이블

**데이터 형식**:

- JSON 또는 S3 URL (향후 결정)
- 순서 정보 (ORDER) 포함
- MISSION_RESULT에 속함

---

## 📌 다음 스텝

### 오늘 작업 (12/16)

- [ ] ERD 물리적 설계 완료 및 Wiki 업로드
- [ ] API 명세서 초안 작성 (채문성)
- [ ] 페이지별 렌더링 방안 문서화 (이용우)
- [ ] SDK 통신 방식 ADR 작성 (김재민)
- [ ] 태스크 #5, #6, #7 착수

### 다음 회의 전까지

- [ ] 3개 태스크 완료
- [ ] 문서 취합 및 리뷰
- [ ] 개발 환경 설정 완료

---

## 🎉 회의 결과

### 명확해진 사항

1. **인프라 구조**: 파일 시스템 → S3 마이그레이션 경로 확정
2. **ERD 설계**: 8개 주요 테이블 구조 완성
3. **비로그인 지원**: GUEST 테이블 설계 완료
4. **작업 분배**: 3명 체제에서 효율적 역할 분담

### 남은 과제

1. NCP 계정 인수인계
2. API 명세서 완성
3. Next.js 렌더링 전략 확정
4. 개발 환경 세팅

---

## 변경 이력

| 날짜       | 작성자 | 변경 내용 |
| ---------- | ------ | --------- |
| 2025-12-16 | 김재민 | 초안 작성 |
