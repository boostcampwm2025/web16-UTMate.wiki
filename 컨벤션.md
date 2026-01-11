# 🛠️ 컨벤션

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

| 도구        | 용도                    |
| ----------- | ----------------------- |
| **Swagger** | REST API 명세 자동 생성 |

---

## 🎨 디자인 시스템

### 폰트

| 항목        | 선택       |
| ----------- | ---------- |
| **웹 폰트** | Pretendard |

---

## 🔍 추가 검토 필요 사항

### 장기 검토 (리팩토링 단계)

- [ ] 타입 공통 패키지 분리 필요성 재검토
- [ ] MongoDB로 로그 저장소 마이그레이션
- [ ] 성능 모니터링 도구 도입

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
