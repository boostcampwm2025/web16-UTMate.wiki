### 5.1 사용자 플로우

#### 제품 소유자 플로우

##### 제품 소유자 테스트 생성

<div align="center">
  <img src="PO-TEST-CREATE.png" width="20%">
</div>

##### 제품 소유자 테스트 관리-미션수정

<div align="center">
  <img src="PO-TEST-MISSION-UPDATE.png" width="40%">
</div>

##### 제품 소유자 테스트 관리-상태수정

<div align="center">
  <img src="PO-TEST-STATE-UPDATE.png" width="40%">
</div>

##### 제품 소유자 테스트 관리-링크복사

<div align="center">
  <img src="PO-TEST-LINK-COPY.png" width="20%">
</div>

##### 제품 소유자 테스트 결과분석

<div align="center">
  <img src="PO-TEST-RESULT-RESEARCH.png" width="40%">
</div>

#### 테스터 플로우

##### 테스트 참여자 흐름도

<div align="center">
  <img src="PARTICIPANTS-TEST-FLOW.png" width="60%">
</div>

#### 전체 플로우(간략화)

```mermaid
flowchart TB
    Start(["시작"]) --> Role{"사용자 역할"}
    Role -- 제작자 --> Dashboard["대시보드"]
    Dashboard --> DashActions{"액션 선택"}
    DashActions -- 새 테스트 만들기 --> CreateTest["테스트 생성 페이지"]
    DashActions L_DashActions_ManageTest_0@-- 기존 테스트 관리 --> ManageTest["테스트 관리 페이지"]
    DashActions -- 결과 확인 --> ResultPage["테스트 결과 페이지"]
    CreateTest --> ManageTest
    ResultPage --> ResultActions{"결과 분석"}
    ResultActions --> Dashboard
    Role -- 테스터 --> TesterEntry{"진입 경로"}
    TesterEntry -- 초대 링크 --> StartTest["테스트 실행 페이지"]
    TesterEntry -- 플랫폼 접속 --> RecommendPage["테스트 추천 페이지"]
    RecommendPage --> ShowRecommend["맞춤 테스트 추천"]
    ShowRecommend --> StartTest
    StartTest --> TaskActions{"테스트 문항"}
    TaskActions -- 과제 수행 --> NextTask{"다음 과제"}
    TaskActions -- 포기/종료 --> QuitPage["중도 포기 페이지"]
    NextTask -- 있음 --> TaskActions
    NextTask -- 완료 --> CompletePage["테스트 완료 페이지"]
    CompletePage --> End2(["종료"])
    QuitPage --> End3(["종료"])

    style Start fill:#e1f5e1,color:#000
    style Dashboard fill:#e1e5ff,color:#000
    style CreateTest fill:#fff4e1,color:#000
    style ManageTest fill:#fff4e1,color:#000
    style ResultPage fill:#ffe1f5,color:#000
    style StartTest fill:#e1f5ff,color:#000
    style RecommendPage fill:#f0e1ff,color:#000
    style CompletePage fill:#e1f5e1,color:#000
    style End2 fill:#e1f5e1,color:#000
    style End3 fill:#ffe1e1,color:#000

    L_DashActions_ManageTest_0@{ curve: linear }
```

#### 전체 플로우

```mermaid
graph TD
      Start([시작]) --> Role{사용자 역할}

      %% 제작자 플로우 (기존 동일)
      Role -->|제작자| Auth1[로그인/회원가입]
      Auth1 --> Dashboard[워크스페이스]
      Dashboard --> DashActions{액션 선택}

      DashActions -->|새 테스트 만들기| CreateTest[테스트 생성 페이지]
      DashActions -->|기존 테스트 관리| ManageTest[테스트 관리 페이지]
      DashActions -->|결과 확인| ResultPage[테스트 결과 페이지]

      %% 테스트 생성 플로우 (기존 동일)
      CreateTest --> SetQuestions[테스트 문항 설정]
      SetQuestions --> SetCriteria[성공 기준 설정]
      SetCriteria --> SetTarget[대상 설정]
      SetTarget --> SetTime[예상 소요 시간 설정]
      SetTime --> SaveTest{저장 및 다음}

      SaveTest -->|테스터 초대| InviteTester[테스터 초대 페이지]
      SaveTest -->|나중에| ManageTest

      InviteTester --> ShareLink[링크 공유/이메일 발송]
      ShareLink --> ManageTest

      %% 테스트 관리 플로우 (기존 동일)
      ManageTest --> ManageActions{관리 액션}
      ManageActions -->|시작/종료/삭제| UpdateStatus[상태 업데이트]
      ManageActions -->|링크 확인| ViewLink[링크 복사/공유]
      ManageActions -->|내용 수정| EditTest[테스트 수정]
      ManageActions -->|결과 보기| ResultPage

      UpdateStatus --> ManageTest
      ViewLink --> ManageTest
      EditTest --> SetQuestions

      %% 결과 페이지 (기존 동일)
      ResultPage --> ResultActions{결과 분석}
      ResultActions --> Heatmap[히트맵 추적]
      ResultActions --> Analysis[결과 분석]
      ResultActions --> ActivityLog[활동 로그 모니터링]
      ResultActions --> Share[결과 공유 - PDF 등]

      Heatmap --> Dashboard
      Analysis --> Dashboard
      ActivityLog --> Dashboard
      Share --> Dashboard

      %% 테스터 진입 플로우 (기존 동일)
      Role -->|테스터| TesterEntry{진입 경로}

      TesterEntry -->|초대 링크| DirectTest[테스트 시작]
      TesterEntry -->|플랫폼 접속| TesterAuth[테스터 로그인/가입]

      TesterAuth --> RecommendPage[테스트 추천 페이지]
      RecommendPage --> SetPersona[페르소나 지정]
      SetPersona --> ShowRecommend[맞춤 테스트 추천]
      ShowRecommend --> SelectTest{테스트 선택}
      SelectTest --> DirectTest

      %% ==========================================
      %% [수정됨] 테스트 실행 플로우 (이미지 반영)
      %% ==========================================

      DirectTest --> TestIntro[테스트 소개 및 안내]
      TestIntro --> RequestAuth[테스트 권한 요청]
      RequestAuth --> AuthCheck{권한 동의 여부}

      AuthCheck -->|거부| AuthDenied[권한 필요 안내]
      AuthDenied --> End1([종료])

      AuthCheck -->|동의| TestPage[테스트 진행 페이지]

      %% 미션 루프 시작
      TestPage --> MissionGuide[단계별 미션 안내]
      MissionGuide --> GiveUpCheck{테스트 포기 여부}

      GiveUpCheck -->|포기| QuitPage[테스트 포기 페이지]
      QuitPage --> End3([종료])

      GiveUpCheck -->|진행| DoTask[미션 수행]
      DoTask --> TaskResult{미션 성공 여부}

      TaskResult -->|성공| SuccessFeed[성공 피드백]
      TaskResult -->|포기/실패| FailFeed[포기 피드백]

      SuccessFeed --> NextCheck{다음 미션이 존재?}
      FailFeed --> NextCheck

      NextCheck -->|예| MissionGuide
      NextCheck -->|아니오| FinalFeed[전체 미션에 대한 피드백]

      FinalFeed --> Reward[감사 메시지/리워드 안내]
      Reward --> End2([종료])

      %% 스타일 정의
      style Start fill:#e1f5e1,color:#000
      style End1 fill:#ffe1e1,color:#000
      style End2 fill:#e1f5e1,color:#000
      style End3 fill:#ffe1e1,color:#000
      style Dashboard fill:#e1e5ff,color:#000
      style CreateTest fill:#fff4e1,color:#000
      style ManageTest fill:#fff4e1,color:#000
      style ResultPage fill:#ffe1f5,color:#000
      style RecommendPage fill:#f0e1ff,color:#000
      style TestPage fill:#e1f5ff,color:#000
      style MissionGuide fill:#e1f5ff,color:#000
      style Reward fill:#e1f5e1,color:#000
```

## 6. UI/UX 기획

### 6.1 주요 화면 구성

#### MVP 와이어프레임

![WIREFRAME](WIREFRAME.png)

#### 프로토타입 예시

![WIREFRAME-EX](WIREFRAME-EX.png)

#### 제작자용 화면 구성

- **대시보드**
- **테스트 생성 페이지**
- **테스트 관리 페이지**
- **테스트 결과 페이지**

#### 테스터용 화면 구성

- **테스트 추천 페이지**
- **테스트 실행 페이지**
- **테스트 완료 페이지**
- **권한 요청 페이지**

### 6.3 Figma 프로토타입

- 링크: [figma](figma.com/make/VHGFxcfUiBaPRGWdi4pXpB/Clean-B2B-SaaS-Design?node-id=0-4&t=qtYYsoZZuakjOikh-1&fuid=1192036236897802948)
