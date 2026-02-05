---
marp: true
theme: uncover
class: lead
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

3주차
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

# 3주차 작업 목록

---

## 1. 사용자 인증

- 중간에 사용자를 넣으면서 생기는 리스크를 피하기 위해 먼저 로그인부터 개발하는 것으로 결정
- Passport 라이브러리 적극 활용하여 빠르게 구현.
- 깃헙 로그인 단일 로그인 시스템
- Access Token, Refresh Token 이중 토큰 전략
- 탈취를 감지할 수 있는 RTR 전략을 사용하여 보안 강화

---

## 2. 랜딩페이지

- UT 서비스를 설명하기 위한 랜딩페이지를 구현
- Nextjs 정적인 페이지

---

## 3. 테스트 워크스페이스 페이지

- 테스트 생성 / 결과 등의 진행상황을 알 수 있는 워크스페이스를 구현

---

## 4. 테스트 생성/수정

- UI 고민 중
- SSR 방식으로 서버까지 쿠키 전달을 위해 NextJS 쿠키스토어 활용
- 테스트 API, 미션(테스트의 하위집합) API 분리하지 않은 상태.
  - `PUT /tests/testId`
  - 테스트 엔티티와 미션 엔티티 한번에 업데이트 하는 방식
  - 테스트 API 미션 API 분리도 고민 중
- 원하는 테스트를 생성하고 수정할 수 있는 페이지를 구현

---

## 5. 마이페이지

회원탈퇴 및 테스트 매칭에 사용되는 페르소나를 설정

---

## 6. 인프라

<img src='../images/infra.png' >

---

## 7. CI/CD

<img src='../images//cicd.png' >

---

## 트랜젝션

- Entity Manager를 매개변수로 하여 서비스 간 전달.
- 이로 인해 매개변수에 manager를 계속 추가 해야 되고, manager가 존재하는지 확인하는 로직이 필연적으로 발생하는 문제.
- nestjs에서 als를 이용하여 트렌잭션 객체를 서비스 간 전파가 가능하다고 공식 문서에서 설명.
- als를 이용하여 트랜젝션을 구현한 라이브러리를 찾아보긴 했으나 도입을 말성이고 있는 상태.

---

```js
 Service
    // 트랜잭션 시작
  await this.dataSource.transaction(async (manager) => {
    // 테스트 업데이트
    const test = await this.testsRepository.findByPublicIdAndOwner(publicId, owner, manager);
    if (!test) {
      throw new NotFoundException('Test not found');
    }
    test.update(updateTestDto.title, updateTestDto.description, updateTestDto.url);
    await this.testsRepository.save(test, manager);

    // 미션 업데이트
    if (updateTestDto.missions) {
      await this.missionsService.updateMissions(test, updateTestDto.missions, manager);
    }

      return { success: true };
  });

Repository
  async findByPublicIdAndOwner(publicId: string, owner: User, manager?: EntityManager) {
    const repo = manager ? manager.getRepository(Test) : this.testsRepository;
    return repo
      .createQueryBuilder('tests')
      .where('tests.publicId = :publicId', { publicId })
      .andWhere('tests.owner_id = :ownerId', { ownerId: owner.id })
      .getOne();
  }
```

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
