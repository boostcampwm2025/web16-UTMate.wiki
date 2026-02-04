# 서버 폴더 구조

## 전체적인 서버 폴더 구조

```
src/
├── main.ts                  # 진입점
├── app.module.ts            # 루트 모듈
│
├── common/                  # 공통 기능
│   ├── config/              # 환경 설정
│   ├── decorators/          # 공통 데코레이터
│   ├── enums/               # 공통 Enum
│   ├── metrics/             # Prometheus 메트릭
│   ├── redis/               # Redis 클라이언트
│   └── storage/             # S3 스토리지
│
├── domain/                  # 비즈니스 로직 (도메인 주도)
│   ├── auth/                # 인증/인가
│   ├── users/               # 사용자 관리
│   ├── tests/               # 테스트 관리 (CQRS)
│   ├── missions/            # 미션 관리
│   ├── participants/        # 참여자 관리
│   ├── mission-result/      # 결과 분석
│   ├── analyzer/            # 분석 엔진
│   └── sdk/                 # SDK 관리
│
└── migrations/              # DB 마이그레이션
```

## 일반적 도메인 구조

```
src/domain
│
├── example/                      # 도메인별 폴더
│   ├── example.module.ts         # 모듈
│   ├── example.controller.ts     # 컨트롤러 ( 수가 많으면 폴더로 정리 )
│   ├── example.service.ts        # 서비스 ( 수가 많으면 폴더로 정리 )
│   ├── example.repository.ts     # 레포지토리 ( 수가 많으면 폴더로 정리 )
│   ├── entities/                 # 엔티티
│   ├── const/                    # 상수
│   ├── enums/                    # 열거형
│   └── spec/                     # 테스트 코드
│
└── migrations/
```

## 주요 특징

### 계층 구조

- **Common**: 재사용 가능한 공통 기능
- **Domain**: 비즈니스 로직 (모듈별 독립적)

### 도메인 구조 (각 도메인 모듈)

- **Controller**: API 엔드포인트
- **Service/Services**: 비즈니스 로직
- **Repository**: 데이터베이스 접근
- **Entity**: TypeORM 엔티티
- **DTO**: 요청/응답 데이터 전달 객체
- **Enum**: 도메인 관련 상수
- **Spec**: Jest 테스트 파일

### 특별한 패턴

- **Tests 도메인**: 기존 거대한 tests.service.ts를 5개의 역할,책임에 따른 개별 서비스로 분리
  - Command (테스트 Create/Update/Delete)
  - Query (테스트 Search/Read)
  - Result (테스트 결과 조회 관련)
  - Member (공동 작업자 관련)
  - Participant (참여자 관련)