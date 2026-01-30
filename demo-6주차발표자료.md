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

6주차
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
- 5주차 : 로그 분석 / 토큰 재발급

---

<center>
<h1> 6주차 주요 작업 내용 </h1>
</center>

---

## 테스트 멤버 초대 기능

> PDF 공유에서 협업으로

**기획 단계의 고민**

- 초기에는 테스트 결과를 **PDF로 공유**하는 기능을 생각
- 하지만 세션 리플레이 등 구체적인 로그 결과 확인은 PDF로 어려움

**해결책: 테스트 멤버 기능 도입**

- 테스트에 멤버를 초대하면 초안 작성, 테스터 모집, 결과 확인, 테스트 관리 등을 **팀 멤버와 협업** 가능
- 구글 시트처럼 즉시 권한 부여 방식

---

## 테스트 멤버 초대 기능 - 권한 설계

**권한 구분**

- **소유자(Owner)**: 멤버 추가/삭제, 테스트 삭제 가능
- **편집자(Editor)**: 테스트 수정 가능, 삭제 불가

**데이터베이스 설계**

- Many-to-Many 관계: `User ↔ TestMember ↔ Test`
- TestMember 테이블에 역할(role) 정보 포함

**검색을 통한 멤버 초대**

- 유저네임으로 검색
- 즉시 권한 부여 (수락 프로세스 없이 간편하게)

---

## 페르소나(Persona) 기능

> 타겟 테스터를 설정하고, 나에게 맞는 테스트를 찾아보세요!

- 사용자 페르소나 : 성별, 연령대, 직종 정보 설정
- 테스트 생성 시 타겟 페르소나 설정 가능
- 공개/비공개 설정
  - Public : 테스트 탐색 페이지에 노출
  - Private : 링크를 통해서만 접근 가능

---

## 테스트 탐색 기능

> 매칭에서 탐색으로의 전환

**공개 테스트 개념 도입**

- 기존: 테스트 참여 링크가 있어야만 테스트 참여 가능
- 개선: 공개 테스트의 경우 **테스트 탐색 페이지**에서 탐색 가능

**기획 변경의 배경**

- 원래는 회원가입 단계에서 입력받은 페르소나 정보로 **테스터를 매칭**해주는 기능을 기획
- 시간/인력 부족으로 빠르게 개발할 수 있는 방향으로 수정
- 페르소나 입력을 **선택**으로 변경
- **필터에 따라 검색**할 수 있는 기능으로 구현

---

## 테스트 탐색 기능 - 구현

**페르소나 기반 필터링**

- 내 페르소나에 맞는 테스트 우선 표시
- 성별, 연령대, 직종별 필터링 가능

**기술 구현**

- JSON 타입 활용한 동적 쿼리
- MySQL의 `MEMBER OF`, `JSON_OVERLAPS` 함수 활용
- 유연한 필터링 로직 구현

**향후 계획**

- 추후 페르소나 바탕으로 필터를 자동 적용해주는 기능 추가 예정

---

## 테스트 결과 페이지 고도화

- 참여자별 보기 / 미션별 보기 페이지 완성
- 이탈(DROPPED) 상태 추가 및 처리
  - 6시간 이상 진행 없을 시 자동 이탈 처리
  - BullMQ + Redis 기반 큐 시스템 구축
- 미션 결과 상세 페이지
  - 로그 분석 데이터 표시 (레이지 클릭, 아이들 타임 등)
  - 클릭 시 세션 리플레이 해당 시점으로 이동
- 이상 현상 필터링 기능

---

## User-Agent 기반 사용자 환경 정보 수집

> 테스트 참여자의 디바이스 환경 분석

**구현 방법**

- SDK에서 API 서버로 로그 전송 시 **User-Agent 헤더**를 읽어서 파싱
- `UAParser.js` 라이브러리 활용

**수집하는 정보**

- OS 정보 (Windows, macOS, iOS, Android 등)
- 브라우저 정보 (Chrome, Safari, Firefox 등)
- 디바이스 정보 (Desktop, Mobile, Tablet 등)

**활용**

- 사용자 분석 / 디버깅에 활용 가능
- 현재 DB에는 저장 완료, 화면 반영은 추후 업데이트 예정

---

## 모니터링 시스템 구축

- Grafana + Prometheus 도입
  - CPU, 메모리, 힙 메모리 사용량 수집
  - HTTP 요청 처리 시간 측정
  - 95 percentile 분석으로 성능 개선 지표 확보
- Redis 다용도 활용
  - 세션 저장소
  - 메시지 큐 (BullMQ)
- 메모리 리미트 설정으로 안정성 확보

---

# 트러블 슈팅

---

## 페르소나 필터링 성능

### 문제 상황

- 성별, 연령대, 직종을 별도 테이블로 분리할지 JSON으로 저장할지 고민
- JSON 컬럼은 인덱스를 탐색할 수 없어 성능 우려

### 해결 방법

- MySQL의 JSON 쿼리 함수 활용 (`MEMBER OF`, `JSON_OVERLAPS`)
- Published 상태 + Public 설정 필터로 대상 데이터 자체를 줄임
- 비정규화 선택으로 조인 비용 절감
- 추후 성능 테스트 계획 수립

---

# 기술적 의사결정

---

## 지연 큐(BullMQ + Redis)를 통한 유저 이탈 처리

> 6시간 이상 반응 없는 참여자 자동 처리

**선택 이유**:

- NestJS 공식 지원
- 기존 Redis 인프라 재사용
- Kafka/RabbitMQ 대비 가벼움

**동작 방식**:

1. **참여자 생성 시점**: 6시간 후에 이탈을 검증하라는 메시지를 큐에 발행
2. **6시간 후**: 해당 메시지를 컨슘하여 DB에서 참여자 상태 조회
3. **이탈 판단**: 참여자가 아직도 미션을 완료하지 않은 상태(PENDING/IN_PROGRESS)라면 이탈로 판단
4. **상태 변경**: 트랜잭션으로 참여자와 미션 결과를 DROPPED 상태로 동시 업데이트

---

## JSON vs 테이블 분리

> 페르소나 데이터 저장 방식

**JSON 타입 선택 이유**:

- MySQL의 JSON 쿼리 함수 지원 충분 (`MEMBER OF`, `JSON_OVERLAPS`)
- 조인 비용 제거
- 검색 기능보다는 필터링 목적
- 페르소나 데이터가 테스트에 종속적

**트레이드오프**:

- 인덱스 활용 불가능
- 추후 성능 테스트 필요

---

# 데모

> UT안의 UT 2탄

**목적**

- 페르소나 기능 소개 : "나에게 맞는 테스트를 찾아보세요!"
- 멤버 공유 기능 : "팀원과 함께 결과를 확인하세요!"
- 개선된 결과 페이지 : "이상 현상을 한눈에 파악하세요!"

[UTMate 사용성 테스트 참가하기](https://utmate.me/participate/G_6JMtjNiU0)

---

# 이후 개발 계획

## 앞으로...

1. 리팩토링 및 코드 품질 개선
2. 성능 최적화 (쿼리 최적화, 캐싱)
3. 추가 UX 개선
