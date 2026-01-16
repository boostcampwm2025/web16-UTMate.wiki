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

# 팀 소개

- 김재민 (J064)
- 이용우 (J201)
- 채문성 (J267)

---

## 사용성 테스트란?

> 우리 서비스가 사용하기 편한가요?

- 사용성 테스트(Usability Test)는 타겟 사용자가 서비스를 이용하는 과정을 관찰하여 **UX의 문제점을 발견하고 개선하는 핵심적인 방법론**.
- 사용자 의견 같은 정성적인 데이터, 실제 행동(클릭, 이동 경로, 소요 시간)등의 정량적인 데이터 기반의 의사결정 가능.

---

# 우리가 해결하고자 하는 문제

---

## 1. 기존 툴은 사용하기 어렵다

- 문제점
  - 기존 유명 해외 사용성 테스트 솔루션들(UserTesting, Maze 등)은 기능이 너무 많고 설정과정이 복잡.
  - 테스트를 어떻게 만들어야 하는지 가이드를 미제공.
  - 한국어 미지원.
- 솔루션
  - 꼭 필요한 기능만 제공, 단계별 설정 과정 제공
  - 테스트 생성 시 팁/가이드 제공
  - 한국어 지원

---

## 2. 기존 사용성 테스트 솔루션은 비싸다.

- 문제점
  - 높은 구독 비용(월 30만원++), 높은 유저 매칭 비용(1건 10만원++)
- 솔루션
  - 금전적 보상(크레딧) + 비금전적 보상(품앗이, 명예점수)으로 참여자를 모집

---

# 핵심 가치

**사용성 테스트 통합 솔루션**

- 사용성 테스트 생성, 관리, 결과 분석을 한 서비스에 진행할 수 있음

**유저 매칭**

- 공개 테스트로 생성시 연령, 관심사 등에 맞는 테스터를 자동으로 매칭
- 테스트 참여자에게는 리워드를 제공하여 참가 동인을 부여

---

# 아키텍쳐

---

## Client, SDK, Server

- Client
  - 테스트 생성자 : 테스트 생성, 관리, 결과 확인
  - 테스트 참여자 : 테스트 참여
- SDK
  - 테스트 대상 사이트에 추가
  - 서버로 로그 전송
  - [링크](https://utmate.me/sdk/utmate-sdk.iife.js)
- Server
  - 클라이언트 API 서버
  - 로그 수신 및 저장(분석)

---

## 서비스 아키텍쳐

<img src='./images-arch.png' width="60%" >

---

## 배포 아키텍쳐

## <img src='./image-cicd.png' width="60%" >

---

## MVP 작업 내용 설명

> 우리 서비스에서 가장 핵심인 로그 수집/분석을 검증

- SDK 개발
- 인증, 테스트 생성 과정 스킵
- 테스트 참여, 테스트 결과 확인 기능 MVP 구현.

---

### 세션 리플레이 도입

- 기존 전략은 로그수집 + 영상 녹화 방식 -> 개발 어려움, 영상 용량 큼
- 영상 녹화 대신 세션 리플레이 기술 도입 -> 화면녹화 영상 대비 용량 절감 효과 (약 90% 감소)
- [rrweb](https://www.rrweb.io/)
- DOM 스냅샷과, 사용자 상호작용, DOM 변화를 객체로 저장하여 이를 다시 재생하는 기술
- [우아한 형제들 도입 사례](https://techblog.woowahan.com/23457/)

---

### SDK 로직 검증

- SDK 프로토타입 개발 및 테스트 사이트에 해당 SDK 삽입
- rrweb event를 서버로 전송 (이벤트 큐, 5초마다 전송)
- jsonl 포맷 파일 형태로 저장
- `fetch API`의 `keepalive` 플래그를 사용 : 페이지 이탈 시 데이터 유실 없이 안정적인 로그 전송
- HTTP의 keep-alive timeout을 전송 주기보다 길게 설정하여, TCP 핸드셰이크 발생 억제 및 네트워크 비용 최적화 (예정)

---

# 이전 작업 목록

- 1주차 : 기획
- 2주차 : MVP 개발(SDK를 통한 로그수집 검증)
- 3주차 : 인증 / 테스트 생성

---

# 이번주 주요 작업 내용

---

## 1. 작업 방식 개선

**개선전**

- **구체적인 페이지 디자인 부재** : MVP단계에서 그린 와이어프레임만 있었음. 협업 어려움.
  > 이 페이지 디자인은 어떻게 할까요? (레퍼런스를 주며) 이런 느낌으로 해주세요~
- **API 명세서 부재** : 협업 어려움.
  > API는 어떻게 할까요? 일단 구현하면 거기에 맞출게요~

**개선후**

- 설계 단계에서 어떤 화면에서, 어떤 버튼을 누르면 어떤 요청이 나가는지 정리 (시니어 피드백 반영)
- 협업 개선
- [엑스칼리드로우](https://excalidraw.com/#json=Br56meqwfmhhFtPWi7Dnl,Tu1E4W5bMMhY_Qyt5sn-Rg)

---

## 2. 다양한 AI 활용

> AI를 더 다양하게 사용해보자

### 에셋 생성

- 서비스에 사용할 에셋을 이미지 생성 AI로 생성
- 더 진짜 같은 서비스
- [로그인 페이지](https://utmate.me/login) 서비스 소개에 활용, 추후 더 활용 예정

### UI 개선

- 페이지 스크린샷 제공후 AI에게 UI 개선점 물어보기
- 테스트 생성 페이지 UI 개선
- [개선 전후 이미지 링크](https://github.com/boostcampwm2025/web16-UTMate/pull/60#issuecomment-3757738261)
- 기업 활용 사례 : [토스 휴리봇](https://toss.tech/article/research-platform-ai)

---

## 3. SDK 연동 확인 기능

테스트 공개 전 SDK가 제대로 설치되었는지 확인하는 기능을 구현

1. HTML 파싱

- 설명 : 서비스 URL 주소로 GET 요청하여 특정 스크립트 태그가 있는지 확인
- 장점 : 단순함
- 단점 : 실제 동작 여부 불확실

2. SDK 헬스 체크

- 설명 : 서비스 페이지를 열어 SDK에서 서버로 연결확인 요청을 보내는 방법
- 장점 : 실제 동작까지 검증
- 단점 : 팝업 발생

현재 두가지 방식으로 모두 구현, 이후 결정

---

## 4. 스토리지 서비스 (NCP Object Storage) 연동

**녹화 데이터 저장 파이프라인**

- 세션 리플레이 로그를 gzip 압축하여 스토리지에 저장
- Pre-signed URL로 안전한 파일 접근
- 에러 발생 시 업로드 파일 삭제로 롤백 처리

```
[클라이언트] → [백엔드] → [스토리지 업로드] → [로그 분석] → [DB에 파일명, 로그 분석 결과 저장]
                                          ↓ (에러 시)
                                   [스토리지 파일 삭제]
```

---

## 5. 테스트 참여 페이지 (진행 중)

테스트 참여링크를 전달받아 테스트를 참여할 수 있는 페이지

- 미션 진행 상황 확인
- 모바일 환경 고려한 세로 레이아웃
- 이탈 시 이어하기 기능(Zustand persist, onRehydrateStorage )

**트러블 메이커**

- 이탈 등 다양한 엣지 케이스들이 많아 개발 어려움

---

## 6. 테스트 수정 페이지 클라이언트 유효성 검사

**React Hook Form + Zod**

도입 이전

- 폼이 유효하지 않은 경우에도 서버로 요청
- 어느 부분이 어떻게 잘못된건지 피드백 부족

도입 후

- 폼이 유효한 경우에만 서버로 요청
- 빠르고 정확한 피드백 제공

---

## 7. 애널리틱스 툴 연동

> 데이터 기반의 의사결정을 해보자

- 구글 애널리틱스
- 기본 데이터 수집 : 페이지뷰, 활성사용자, 유입경로 등 데이터 수집
- 웹 바이탈 지표 수집
  - LCP, CLS 등 지표 수집
  - 일회성 측정이 아닌 프로덕션 환경에서 실제 데이터 누적 수집
  - 성능 개선 리팩토토링 이후 성과 측정 지표로 활용 가능
  - [Next.js 가이드](https://nextjs.org/docs/app/guides/analytics#web-vitals)
- 이벤트 기반 전환율 측정(예정)
  - 특정 기능의 사용성을 데이터 기반을 측정 가능

---

## 8. 사전예약

> 지금 당장 사용자한테 필요한건 뭘까

- 베타 서비스 출시 메일 보내주는 사전예약 서비스
- 개발동기 증가
- 미래 사용자 확보
- [많관부](https://utmate.me/pre-register)

---

# 기술적 고민

---

## 테스트 상태 정책

**문제**: 이미 공개된 테스트를 수정하면 기존 테스트 결과 데이터와 불일치 발생

**결정**:

- 한번 공개(publish)하면 수정 불가
- Draft -> Publish -> Archived 의 단방향 상태 흐름
- 가장 단순하고 안전한 방식
- 하지만 사용자가 불편할 수 있음

**개선방안**

- 수정하려면 테스트를 복제해서 새로 생성

---

## 미션 결과 API 설계

**고민**: 테스트 이어하기 기능을 위해서, 테스트 참여자가 어디까지 미션을 진행했는지 확인하는 API 필요함.

1. 요약 데이터 : `{ nextMissionStep : 3 }`

- 어디로 가야하는지만 알려줌
- 직관적임, 범용성 낮음

2. 전체 데이터 : `{ missionResult : [...] }`

- 현재까지 진행된 결과 목록을 반환
- 프론트에서 이를 받아서 처리해야함. 범용성 높음 (Restful??)

**결정**: 범용적인 API 설계인 2번안

---

## 테스트 이탈 판단

**시간 기반 이탈 판정**

**문제**: 테스트 결과 확인히 테스트를 진행 중인 사용자와 이탈한 사용자를 어떻게 구분?

**해결**:

- DB에는 "미완료" 상태로 저장
- 조회 시점에 일정시간(1~2시간) 경과했으면 "이탈"로 표시

**장점**

- 구현이 단순함

---

## 액세스 토큰 재갱신

- 인증시 액세스 토큰/리프레시 토큰을 둘다 사용하며 보안과 편의성을 둘 다 가져감.
- 프론트에서 액세스 토큰 재갱신 로직 구현 필요
- 까다로운 부분 : 클라이언트(브라우저)에서 API를 호출하기도 하고, 서버(Next.js)에서 API를 호출하기도 함.
- Next.js Proxy(구 Middleware)와 서버/클라이언트 공통 HTTP 클라이언트로 액세스 토큰 재갱신 로직을 구현할 예정

---

# 이후 개발 계획

---

## 개발 우선순위

- 0순위 (프로토타입)
  - 웹사이트 연동을 위한 SDK 개발 및 로그 수집 파이프라인 구축.
- 1순위 :
  - 테스트 생성(URL, 미션 입력) 기능.
  - 초대 링크를 통한 테스터 참여 및 미션 수행(성공/실패) 로직.
  - 기본 결과 대시보드(성공률, 기본 로그).

---

## 개발 우선순위

- 2순위:

  - 히트맵, 마우스 트래킹 등 시각화 분석 기능 고도화.
  - 테스트 목록 추천 및 우선 노출 알고리즘 적용.
  - 결과 리포트 내보내기 및 공유 기능

- 3순위 :
  - 테스터 매칭 시스템 & 리워드 시스템
  - 결과 리포트 AI 요약 기능
