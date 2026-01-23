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

5주차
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

> UT 이거 참 좋은데, 더 많은 사람들이 UT를 할 수 있으면 좋겠다.
---

## 1. 기존 UT 솔루션 서비스는 사용하기 어렵다.
- 문제점 : 기존 유명 해외 사용성 테스트 솔루션들(UserTesting, Maze 등)은 기능이 너무 많고 설정과정이 복잡.

- 솔루션 : 꼭 필요한 기능만 제공, 단계별 설정 과정 제공

## 2. 기존 UT 솔루션 서비스는 비싸다.

- 문제점 : 높은 구독 비용(월 30만원++), 높은 유저 매칭 비용(1건 10만원++)
- 솔루션 :금전적 보상(크레딧) + 비금전적 보상(품앗이, 명예점수)으로 참여자를 모집

---

# 핵심 가치

**사용성 테스트 통합 솔루션**

- 사용성 테스트 생성, 관리, 결과 분석을 한 서비스에 진행할 수 있음
- 세션 리플레이 기능

**유저 매칭**

- 공개 테스트로 생성시 연령, 관심사 등에 맞는 테스터를 자동으로 매칭
- 테스트 참여자에게는 리워드를 제공하여 참가 동인을 부여

---

<center>
<h1> 아키텍쳐 <h1>
</center>

---

## Client, SDK, Server

- Client
  - 테스트 생성자 : 테스트 생성, 관리, 결과 확인
  - 테스트 참여자 : 테스트 참여
- SDK
  - 테스트 대상 사이트에 추가
  - 서버로 rrweb 로그 전송
  - [링크](https://utmate.me/sdk/utmate-sdk.iife.js)
- Server
  - 클라이언트 API 서버
  - 로그 수신 및 저장(분석)

---

## 서비스 아키텍쳐

<center>
  <img src='./images-arch.png' width="60%" >
</center>

---

## 배포 아키텍쳐

<center>
  <img src='./image-cicd.png' width="60%"  >
</center>

---

# 이전 작업 목록

- 1주차 : 기획
- 2주차 : MVP 개발(SDK를 통한 로그수집 검증)
- 3주차 : 인증 / 테스트 생성
- 4주차 : 테스트 참여 / 결과


---

<center>
<h1> 5주차 주요 작업 내용 </h1>
</center>

---

## 로그 분석

- 로그 파일을 스토리지 서비스에 업로드하기 전 분석모듈이 분석
- Idle Time(장기간 반응 없음), Rage Clicks(짧은 시간에 과도한 클릭) 등 이상현상 감지 및 통계
- JSON 형식으로 DB 저장
- 이벤트 타임스탬프 제공하여 클라이언트에서 해당시점 리플레이 가능

---

## 큐 기반 토큰 재발급

- 액세스 토큰 + 리프레시 토큰 사용 중이여서 액세스 토큰 만료시 리프레시 토큰으로 액세스 토큰을 재발급할 필요가 있었음
- 공통 `fetch` 유틸 함수 `clientFetcher` 구현
- 여러번 401 에러가 나도 한번만 액세스 토큰 재갱신(`/auth/reissue`) 요청
- 액세스 토큰 재갱신 성공시 큐에 담긴 요청 재시도

---

## 자잘한 개선사항

- 미션 세션 기능 도입
- 프라이버시 개선 : 로그 수집 시 모든 인풋 마스킹 (데모 피드백 반영)

---

# 트러블 슈팅

---

# PNA

> 창을 닫는 순간 로그 전송이 잘 안되는 현상.

### 문제 상황
  - 배포 환경(Https)에서 로컬 환경(localhost)로 로그를 서버로 전송 중
  - 일반적인 로그 전송은 문제가 없지만 창을 닫는 순간에 로그 전송 안되는 현상
  - `fetch`의 `keepalive` 옵션으로 요청이 백그라운드에서 안정적으로 처리될 수 있도록 설정.

---

# PNA

### 문제 원인
- 창이 닫히면서 발생하는 요청이여서 개발자 도구로 디버깅이 어려움.
- chrome://net-export을 통해 네트워크 요청을 분석.
- https 환경에서 local 환경으로의 요청을 브라우저가 차단하는 보안 [PNA](https://wicg.github.io/private-network-access/) 정책.
- 윈도우 활성화 상태의 요청은 경고만 하나, 비활성화 상태에서의 요청이 차단됨

### 해결방법
- 개발 환경(localhost)에서만 발생하는 문제로 판단
- 배포 환경에서는(https) 문제없음을 확인

---

# PNA

<center>
  <img src='./image-pna.jpeg' height=500/>
</center>

---

## NCP Storage Object CORS 에러

- 로그 파일을 스토리지 서비스에 저장, Presigned URL로 요청하여 접근
- `src` 속성으로 가져올 수 있는 이미지나 비디오 자원과 다름
- 클라이언트(자바스크립트)에서 파일 데이터를 읽기위해 `fetch 요청` -> CORS 에러

- 해결방법
  1. CORS 설정 (해결!)
    - 콘솔(웹)으로 설정할 수 없고, http 요청을 보내야해서 매우 불편
  2. 프록시
    - API 서버로 프록시하여 CORS 우회, API 서버 부하
---
# 데모

> UT안의 UT

**목적**
- UT : "우리 UT 생성 기능이 사용하기 편한가요?"
- 서비스 소개 : "우리 서비스를 사용하면 UT 결과를 이렇게 볼 수 있어요."

[UTMate 사용성 테스트 참가하기](https://utmate.me/participate/G_6JMtjNiU0)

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

---

## 앞으로...

1) 테스트 결과 제공 기능 고도화
2) 테스터 매칭 기능 도입
