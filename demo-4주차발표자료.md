---
marp: true
theme: uncover
class: lead
style: |
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');
  section {
    font-family: 'Pretendard', sans-serif;
  }
  /* 1단 제목(#)만 있는 슬라이드: 중앙 정렬 */
  section.header-center h1 {
    text-align: center;
  }
  section.header-center {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  /* 2단 제목(##)이 있는 일반 슬라이드: 좌측 상단 고정 */
  section h2 {
    position: absolute;
    left: 70px;
    top: 50px;
    text-align: left;
    font-size : 1.5rem
  }

  section h3 {
    font-size : 1rem;
    text-align: left;
  }

  section {
    padding-top: 150px; 
    justify-content: flex-start;
  }
  .tiled-content {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-top: 120px;
  }
  .tile {
    background: #f8fafc;
    padding: 30px;
    border-radius: 20px;
    border: 1px solid #e2e8f0;
    text-align: center;
  }
  .user {
    font-size: 50px;
    color: #2563eb;
    margin-bottom: 20px;
    display: block; /* 중앙 정렬을 위해 */
  }

  .tile h3 { font-size: 28px; color: #0f172a; margin: 10px 0; }
---

# 세상에서 제일 쉬운 사용성 테스트가 온다.

4주차
프로젝트 : UTMate
팀 : **노잼쿠키**
[깃허브](https://github.com/boostcampwm2025/web16-UTMate) / [서비스](https://utmate.me/)

---

# 팀 소개

---

## 사용성 테스트란?

### 실제 사용자의 경험을 측정

- 사용성 테스트(Usability Test)는 타겟 사용자가 서비스를 이용하는 과정을 관찰하여 **UX의 문제점을 발견하고 개선하는 핵심적인 방법론**.
- 단순한 설문조사가 아니라, 실제 행동(클릭, 이동 경로, 소요 시간)을 분석하여 데이터 기반의 의사결정을 가능.

---

# 우리가 해결하고자 하는 문제

---

## 1. 기존 툴은 사용하기 어렵다

- 문제점 :
  - 기존 유명 해외 사용성 테스트 솔루션들(UserTesting, Maze 등)은 기능이 너무 많고 설정과정이 복잡.
  - 테스트를 어떻게 만들어야 하는지 가이드를 미제공.
  - 한국어 미지원.
- 솔루션 :
  - 꼭 필요한 기능만 제공, 단계별 설정 과정 제공
  - 테스트 생성 시 팁/가이드 제공
  - 한국어 지원

---

## 2. 기존 사용성 테스트 솔루션은 비싸다.

- 문제점 : 높은 구독 비용(월 30만원++), 높은 유저 매칭 비용(1건 10만원++)
- 솔루션 : 금전적 보상(크레딧) + 비금전적 보상(품앗이, 명예점수)으로 참여자를 모집

---

# 핵심 가치

---

## 사용성 테스트 통합 솔루션

- 사용성 테스트 생성, 관리, 결과 분석을 한 서비스에 진행할 수 있음

---

## 유저 매칭

- 공개 테스트로 생성시 연령, 관심사 등에 맞는 테스터를 자동으로 매칭
- 테스트 참여자에게는 리워드를 제공하여 참가 동인을 부여

---

# 아키텍쳐

---

## Client, SDK, Server

<img src='../images/trinity.png' >

---

## MVP 작업

> 우리 서비스에서 가장 핵심인 로그 수집/분석을 검증

- SDK 개발
- 인증, 테스트 생성 과정 스킵
- 테스트 참여, 테스트 결과 확인 기능 MVP 구현.

---

### 세션 리플레이 - [RRWEB](https://www.rrweb.io/)

- 화면녹화 영상 대비 용량 절감 효과 (약 <90%)
- 단순히 화면 녹화하는 방식이 아닌 사용자에 스냅샷과 상호작용을 객체로 저장하여 이를 다시 재생하는 기술
- 단순히 로그 분석뿐만 아니라 사용자에 움직임을 동영상 형태로 제공하여 직관적인 분석이 가능
  우아한 형제들 도입 사례 :[우아한 테크 블로그](https://techblog.woowahan.com/23457/)

---

### SDK 작업

- rrweb event를 서버로 전송
- 이벤트 큐 : 5초마다 전송
- fetchAPI의 keepalive 플래그를 통해 페이지 이탈 시 데이터 유실 없이 안정적인 로그 전송
- Http의 keep-alive timeout을 전송 주기보다 길게 설정하여, TCP 핸드셰이크 발생 억제 및 네트워크 비용 최적화
- jsonl 포맷 파일 형태로 저장

---

# 이전 작업 목록

---

## 이전 작업 목록

- 1주차 : 기획
- 2주차 : MVP 개발(SDK를 통한 로그수집 검증)
- 3주차 : 로그인/ 테스트 생성

---

# 4주차 작업 목록

---

## 작업 방식 개선(이전)

- 개선전
- 와이어프레임 부재 : 피그마 없음, 이 페이지 디자인은 어떻게 할까요? (레퍼런스를 주며) 이런 느낌으로 해주세요~~
- API 명세 부재 : API는 어떻게 할까요? 일단 구현하면 거기에 맞출게요~~

---

## 작업 방식 개선(이전)

- 개선후

- 월요일에 어떤 화면에서 어떤 버튼을 누르면 어떤 요청이 나가는지 정리
- [엑스칼리드로우 링크]
- 같은 이해 정도 증가

---

# 이후 개발 계획

---

## 개발 우선순위

- 0순위(프로토타입)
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
