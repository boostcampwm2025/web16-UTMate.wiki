# 📖 Wiki 작성 가이드

> GitHub Wiki 사용법 및 작성 팁
> 작성일: 2025-12-08

---

## 📌 Wiki 기본 구조

우리 팀 Wiki는 **flat 구조**로 구성되어 있습니다.

```
wiki/
├── Home.md                                    # 메인 페이지
├── _Sidebar.md                                # 사이드바 (모든 페이지에 표시)
├── GroundRules-*.md                           # 팀 규칙
├── Planning-*.md                              # 계획 및 백로그
├── Architecture-*.md                          # 아키텍처 문서
├── Process-*.md                               # 회의록, 회고, 트러블슈팅
├── TechStack-*.md                             # 기술 스택
└── Wiki-Guide.md                              # 이 문서
```

### 파일명 규칙

**형식:** `Category-Filename.md`

**예시:**

- `GroundRules-Core-Rules.md`
- `Process-Meeting-20251104.md`
- `TechStack-Frontend.md`

**주의사항:**

- ❌ 폴더 구조 사용 금지 (GitHub Wiki는 flat 구조만 지원)
- ❌ 공백 사용 금지 → 하이픈(`-`) 사용
- ✅ 날짜 형식: YYYYMMDD

---

## 🔗 링크 작성 방법

### 내부 페이지 링크

GitHub Wiki에서는 **파일명에서 `.md` 확장자를 제외**하고 링크를 작성합니다.

````markdown
✅ 올바른 방법
[팀 그라운드 룰](GroundRules-Core-Rules)
[Frontend 기술 스택](TechStack-Frontend)

### 외부 링크

```markdown
[GitHub](https://github.com)
[NestJS 공식 문서](https://docs.nestjs.com)
```
````

### GitHub 사용자 링크

```markdown
[@jammin94](https://github.com/jammin94)
```

---

긴 문서의 경우 목차를 추가합니다.

```markdown
## 목차

- [섹션 1](#섹션-1)
- [섹션 2](#섹션-2)
- [섹션 3](#섹션-3)
```

---

## 💡 유용한 팁

### 1. 템플릿 활용

새로운 문서 작성 시 기존 템플릿을 복사하여 사용하세요.

- [트러블슈팅 템플릿](Process-Troubleshooting-Template)
- [회고 템플릿](Process-Retrospective-Template)

### 2. 접기/펼치기 (Collapsible)

````markdown
<details>
<summary>클릭하여 펼치기</summary>

---

## ⚠️ 주의사항

### GitHub Wiki 특성

1. **폴더 구조 미지원**

   - GitHub Wiki는 flat 구조만 지원
   - 파일명으로 계층 구조 표현 (`Category-Subcategory-Title.md`)

2. **파일명 제약**

   - 공백, 특수문자 사용 시 링크 문제 발생 가능
   - 하이픈(`-`) 또는 언더스코어(`_`) 사용 권장

3. **실시간 협업 제한**
   - 동시 편집 시 충돌 발생 가능
   - 작업 전 `git pull` 필수

### 로컬 편집 워크플로우

```bash
# 1. Wiki 클론
git clone https://github.com/[org]/[repo].wiki.git

# 2. 최신 변경사항 가져오기
git pull origin master

# 3. 파일 수정

# 4. 변경사항 커밋
git add .
git commit -m "문서 업데이트"

# 5. Push
git push origin master
```
````

---

## 🔄 Wiki 유지보수

### 정기 점검 항목

- [ ] 오래된 정보 업데이트
- [ ] HOME.md, \_Sidebar.md 최신화
- [ ] 변경 이력 업데이트

---

## 변경 이력

| 날짜       | 변경 내용 | 작성자 |
| ---------- | --------- | ------ |
| 2025-12-08 | 초기 작성 | 김재민 |
