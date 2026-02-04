# 시작하기

## 요구 사항
- Node.js 18.x 이상
- pnpm
- docker

## 저장소 클론

```bash
git clone https://github.com/boostcampwm2025/web16-UTMate.git
cd web16-UTMate
```

## 환경 변수 설정

```bash
cp .env.example .env
```

## 의존성 설치

```bash
pnpm install
```

## 로컬 db/redis/nginx 실행(docker)
```bash
pnpm db:up
```

## 서버 실행
```bash
pnpm dev
```

## 접속 주소
- **클라이언트**: http://localhost:3000
- **서버**: http://localhost:8080
- **SDK**: http://localhost:80 (nginx)