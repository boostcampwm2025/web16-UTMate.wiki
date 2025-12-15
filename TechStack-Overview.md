# 🛠️ 기술 스택

> WEB16 팀 프로젝트 기술 스택 문서
> 작성일: 2025-12-15

---

## 📊 기술 스택 개요

### 아키텍처

```
┌─────────────────┐
│   Client App    │  Next.js + Tailwind CSS
│   (Next.js)     │
└────────┬────────┘
         │
         │ HTTP/HTTPS
         │
┌────────▼────────┐
│   API Server    │  NestJS + TypeORM
│   (NestJS)      │
└────┬────────┬───┘
     │        │
     │        └──────┐
     │               │
┌────▼─────┐   ┌────▼────┐
│  MySQL   │   │  Redis  │
│ Database │   │  Cache  │
└──────────┘   └─────────┘

┌─────────────────┐
│   Target Site   │
│  (사용자 웹)    │
└────────┬────────┘
         │
         │ SDK 설치
         │
┌────────▼────────┐
│  UX SDK         │  Vanilla JS + Vite
│  (Script)       │
└─────────────────┘
```

---

## 🎨 프론트엔드

### Core

| 기술 | 버전 | 용도 |
|------|------|------|
| **Next.js** | 15.x | React 프레임워크, SSR/SSG |
| **React** | 19.x | UI 라이브러리 |
| **TypeScript** | 5.x | 타입 안정성 |

### 상태 관리

| 기술 | 용도 |
|------|------|
| **Zustand** | 전역 상태 관리 |

### 스타일링

| 기술 | 용도 |
|------|------|
| **Tailwind CSS** | 유틸리티 기반 CSS 프레임워크 |
| **Pretendard** | 웹 폰트 |

### 폼 & 데이터 페칭

| 기술 | 용도 | 비고 |
|------|------|------|
| **React Hook Form** | 폼 관리 | 개발 시 추가 검토 |
| **Fetch API** | HTTP 클라이언트 | 네이티브 API |
| **TanStack Query** | 서버 상태 관리 | 도입 시 SSR과의 관계 검토 필요 |

### 개발 도구

| 기술 | 용도 |
|------|------|
| **pnpm** | 패키지 매니저 |
| **ESLint** | 코드 린팅 (RushStack 플러그인) |
| **Prettier** | 코드 포맷팅 |

---

## 🖥️ 백엔드

### Core

| 기술 | 버전 | 용도 |
|------|------|------|
| **NestJS** | 10.x | Node.js 프레임워크 |
| **TypeScript** | 5.x | 타입 안정성 |

### 데이터베이스 & ORM

| 기술 | 용도 |
|------|------|
| **MySQL** | 관계형 데이터베이스 |
| **TypeORM** | ORM (Object-Relational Mapping) |
| **Redis** | 캐싱, 세션 저장소 |

### 인증 & 보안

| 기술 | 용도 |
|------|------|
| **JWT** | 토큰 기반 인증 |
| **Passport.js** | 인증 미들웨어 (OAuth 사용 시) |
| **bcrypt** | 비밀번호 해싱 |

### 개발 도구

| 기술 | 용도 |
|------|------|
| **pnpm** | 패키지 매니저 |
| **ESLint** | 코드 린팅 |
| **Prettier** | 코드 포맷팅 |

---

## 📦 SDK

### Core

| 기술 | 용도 |
|------|------|
| **Vanilla JavaScript** | 순수 JavaScript |
| **TypeScript** | 타입 안정성 |
| **Vite** | 번들러 |

### 주요 라이브러리

| 기술 | 용도 |
|------|------|
| **rrweb** | 세션 리플레이 기록 (ADR-002 참고) |

---

## 🚀 인프라 & DevOps

### 서버

| 항목 | 선택 | 사양 |
|------|------|------|
| **클라우드** | 네이버 클라우드 | - |
| **웹 서버** | 인스턴스 | 8GB RAM |
| **DB 서버** | 마이크로 인스턴스 | MySQL 전용 |

### 컨테이너 & 배포

| 기술 | 용도 |
|------|------|
| **Docker** | 컨테이너화 (개발 환경 제외) |
| **Nginx** | 리버스 프록시, 정적 파일 서빙 |

### 모니터링 & 로깅

*추후 결정 예정*

---

## 🏗️ 모노레포 구조

```
/
├── apps/
│   ├── client/          # Next.js 프론트엔드
│   ├── server/          # NestJS 백엔드
│   └── sdk/             # UX 리서치 SDK
│
├── packages/
│   ├── eslint/          # ESLint 공통 설정
│   └── ts-config/       # TypeScript 공통 설정
│
├── pnpm-workspace.yaml  # pnpm 워크스페이스 설정
└── package.json         # 루트 package.json
```

---

## 📋 코드 품질 관리

### Linting

| 설정 | 내용 |
|------|------|
| **ESLint** | RushStack 플러그인 기반 |
| **추가 플러그인** | eslint-plugin-import |
| **규칙** | 기본 권장 설정 + 팀 커스텀 |

**참고 자료:**
- [우아한형제들 기술블로그 - RushStack ESLint](https://techblog.woowahan.com/15903/)

### Formatting

| 설정 | 내용 |
|------|------|
| **Prettier** | 기본 권장 설정 |
| **탭 간격** | 2칸 |
| **세미콜론** | 자동 |

---

## 🔄 Git 워크플로우

### Branch Strategy

**Git Flow 사용**

```
main (프로덕션)
  │
  └── develop (개발 기본 브랜치)
        │
        ├── feature/기능명
        ├── release/버전
        └── hotfix/이슈명
```

### Commit Convention

**Conventional Commits 방식**

```
<type>: <description>

예시:
feat: 사용자 로그인 API 구현
fix: 세션 만료 버그 수정
docs: README 업데이트
style: 코드 포맷팅
refactor: 인증 로직 리팩토링
test: 로그인 테스트 추가
chore: 패키지 업데이트
```

**규칙:**
- 이모지 사용 ❌
- 제목은 50자 이내
- 본문은 72자마다 줄바꿈

---

## 📝 API 문서화

| 도구 | 용도 |
|------|------|
| **Swagger** | REST API 명세 자동 생성 |

---

## 🎨 디자인 시스템

### 폰트

| 항목 | 선택 |
|------|------|
| **웹 폰트** | Pretendard |

### UI 컴포넌트

| 항목 | 방침 |
|------|------|
| **컴포넌트 라이브러리** | 사용하지 않음 |
| **구현 방식** | Figma 디자인 기반 직접 구현 |
| **스타일링** | Tailwind CSS |

---

## 🔍 추가 검토 필요 사항

### 단기 검토 (개발 시작 전)
- [ ] TanStack Query + Next.js SSR 조합 검토
- [ ] React Hook Form 적합성 검증
- [ ] 타입 공통 패키지 분리 필요성 재검토

### 장기 검토 (리팩토링 단계)
- [ ] MongoDB로 로그 저장소 마이그레이션
- [ ] SDK CDN 배포 방식 개선
- [ ] 성능 모니터링 도구 도입

---

## 🚨 제약 사항

### 백엔드 요구사항
- ✅ 데이터베이스를 웹 서버와 분리
- ⚠️ Docker는 개발 환경에서는 선택적 사용
- ⚠️ MySQL은 소스로부터 설치 또는 패키지 매니저 사용

### 비용 제약
- 월 예산: ~10만원 (2개월 운영 시 ~20만원)
- 현재 계획: 약 18만원 (웹 서버 16만원 + DB 서버 2만원)

---

## 📚 참고 자료

### 공식 문서
- [Next.js 공식 문서](https://nextjs.org/docs)
- [NestJS 공식 문서](https://docs.nestjs.com)
- [TypeORM 공식 문서](https://typeorm.io)

### 기술 블로그
- [우아한형제들 - RushStack ESLint](https://techblog.woowahan.com/15903/)

### ADR (Architecture Decision Record)
- [ADR-001: Target Integration](Architecture-ADR-001-Target-Integration)
- [ADR-002: Session Replay](Architecture-ADR-002-SessionReplay)

---

## 변경 이력

| 날짜 | 변경 내용 | 작성자 |
| ---------- | --------- | ------ |
| 2025-12-15 | 초기 작성 | 김재민 |
