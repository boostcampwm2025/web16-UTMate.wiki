---
marp: true
paginate: true
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');

:root {
  font-family: Inter, Helvetica, Arial;
}

section {
  background-color: #ffffff;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  color: oklch(0.6437 0.1353 161.72) ;
}

a {
  color: oklch(0.7437 0.1353 161.72)
}

code {
  background-color: #ffffffad;
}

mark {
  background-color: #eaa2ee;
  padding: 0 2px 2px;
}

pre {
  background-color: #ffffffad;
}

section::after {
  font-size: 0.75em;
  content: attr(data-marpit-pagination) " / " attr(data-marpit-pagination-total);
}

img[alt~="center"] {
  display: block;
  margin: 0 auto;
}

/* blue 클래스 */
section.blue {
  background-color: #ffffff;
  background-image: linear-gradient(to bottom right, #cadaf7 5%, #87a7e4 95%);
}

section.blue>h1,
section.blue>h2,
section.blue>h3,
section.blue>h4,
section.blue>h5,
section.blue>h6 {
  color: #214484;
}

section.blue>a {
  color: #303ca6;
}

section.blue::after,
section.blue>footer,
section.blue>header {
  color: #303ca6;
}

/* tinytext 클래스 */
section.tinytext>p,
section.tinytext>ul,
section.tinytext>blockquote {
  font-size: 0.65em;
}
</style>

# 세상에서 제일 쉬운 사용성 테스트가 온다.

4주차
프로젝트 : UTMate
팀 : 노잼쿠키
[깃허브](https://github.com/boostcampwm2025/web16-UTMate) / [서비스](https://utmate.me/)

---

# 이번 주 핵심 성과

---

## 테스트 실행 흐름 완성

> 테스트 생성부터 참여까지의 전체 파이프라인 구축

- 테스트 생성 → SDK 연동 확인 → 테스트 공개 → 참여자 참여
- 배포 환경에서 End-to-End 테스트 완료
- 구글 애널리틱스 연동으로 서비스 모니터링 기반 구축

---

# 주요 작업 내용

---

## 1. SDK 연동 확인 기능

---

### SDK 연동 검증 방식

테스트 공개 전 SDK가 제대로 설치되었는지 확인하는 기능을 구현했다.

**두 가지 방식 비교**

| 방식         | 장점               | 단점                  |
| ------------ | ------------------ | --------------------- |
| HTML 파싱    | 단순함             | 실제 동작 여부 불확실 |
| SDK 헬스체크 | 실제 동작까지 검증 | 팝업/alert 발생       |

**결정**: SDK 헬스체크 방식 채택

- 스크립트 태그만 있고 실제로 동작 안 하는 경우도 감지 가능

---

## 2. S3 (NCP Object Storage) 연동

---

### 녹화 데이터 저장 파이프라인

- 세션 리플레이 로그를 gzip 압축하여 S3에 저장
- Pre-signed URL로 안전한 파일 접근
- 에러 발생 시 업로드 파일 삭제로 롤백 처리

```
[클라이언트] → [백엔드] → [S3 업로드] → [DB에 파일명 저장]
                  ↓ (에러 시)
             [S3 파일 삭제]
```

---

## 3. 테스트 참여 페이지 구현

---

### 테스트 참여 UI

- 미션별 진행 상황을 보여주는 프로그레스 바
- 세로 레이아웃으로 모바일 대응 준비
- 서비스 로고 표시 (링크 없이, 이탈 방지)

**주요 UX 결정사항**

- 이전 버튼 제거: 세션 리플레이 로그 중복 방지
- 미션 시작 전 안내: "한번 제출 후에는 수정 불가능합니다"

---

## 4. 클라이언트 유효성 검사

---

### React Hook Form + Zod

테스트 생성 시 필수 항목 누락 방지

**검사 시점**

- 필드 입력 완료 시 (blur)
- 저장/다음 버튼 클릭 시

**개선 사항**

- 버튼 비활성화 → 에러 메시지 표시 방식으로 변경
- 미션 탭에 에러 표시 (빨간 점)

---

## 5. 구글 애널리틱스 연동

---

### 서비스 모니터링 기반 구축

- 페이지뷰, MAU, DAU 자동 수집
- Next.js 웹 바이탈 지표 수집 (LCP, CLS 등)
- 프로덕션 환경에서만 이벤트 전송

**활용 계획**

- 리팩토링 전후 성능 비교
- 사용자 행동 분석

---

# 기술적 결정사항

---

## 테스트 상태 정책

**문제**: 공개된 테스트를 수정하면 기존 결과 데이터와 불일치 발생

**결정**: 한번 공개(publish)하면 수정 불가

- 수정하려면 테스트를 복제해서 새로 생성
- 가장 단순하고 안전한 방식

---

## API 설계 - 순환 참조 해결

**문제**: 모듈 간 순환 참조 발생

**해결**: 1대다 관계에서 "다" 쪽에서 "1"을 참조하는 구조로 통일

```
[테스트] ← [참가자 생성 API]
[미션] ← [미션 리절트 API]
```

---

## 미션 리절트 API 설계

**고민**: 요약 데이터만 줄 것인가, 전체 데이터를 줄 것인가

**결정**: 전체 데이터를 범용적으로 반환

- 프론트에서 필요에 따라 조립해서 사용
- 결과 대시보드에서도 동일 API 재사용 가능

---

# 이탈 처리 전략

---

## 시간 기반 이탈 판정

**문제**: 진행 중인 사용자와 이탈한 사용자를 어떻게 구분?

**해결**:

- DB에는 "미완료" 상태로 저장
- 조회 시점에 1-2시간 경과했으면 "이탈"로 표시

**장점**

- 구현이 단순함
- 재참여 가능 (이탈했던 사람이 돌아와서 완료 가능)

---

# 배포 및 테스트

---

## v0.0.3 릴리즈

- 테스트 참여 API 연동 확인
- 배포 환경에서 정상 동작 검증
- 환경변수 이슈 해결 (SDK 도메인)

**발견된 예외 케이스**

- 미션 0개인 테스트가 공개됨 → 최소 1개 필수로 수정 필요
- 404 페이지 미구현

---

# 아키텍처 업데이트

---

## S3 추가

```
[Client] ──→ [Server] ──→ [S3 Object Storage]
                │                   ↑
                └──→ [DB] ←────────┘
                          (파일명 저장)
```

---

# 이전 작업 목록

---

## 주차별 진행 상황

- 1주차 : 기획
- 2주차 : MVP 개발 (SDK를 통한 로그수집 검증)
- 3주차 : 로그인 / 테스트 생성
- **4주차 : 작업 방식 개선, 테스트 실행 설계, 테스트 참여 구현, SDK 연동, S3 연동**

---

# 다음 주 계획

---

## 5주차 목표

- **테스트 결과 대시보드 구현**

  - 서머리, 미션별 보기, 참여자별 보기
  - 세션 리플레이 재생

- **예외 케이스 처리**

  - 미션 0개 공개 방지
  - 404 페이지 구현

- **UX 개선**
  - 테스트 복사 기능
  - 공개 시 URL 안내

---

## 개발 우선순위 (전체)

- **완료**: SDK 개발, 테스트 생성, 테스트 참여
- **진행 중**: 결과 대시보드
- **예정**: 히트맵, 테스터 매칭, 리워드 시스템

---

# 감사합니다

---
