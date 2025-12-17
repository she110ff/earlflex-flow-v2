## 1) 목표 아키텍처

```mermaid
flowchart LR
  B[Browser Console (React/Vite)] -->|HTTPS JSON| API[FastAPI (Auth + Control Plane)]
  API -->|enqueue| R[Redis Queue]
  W[Worker (Jobs/LangGraph)] -->|consume| R

  API --> PG[(PostgreSQL: earlflexflow)]
  W --> PG

  API --> S3[(S3 Storage: Dev=MinIO, Prod=AWS S3)]
  W --> S3
```

원칙:

- **Console은 DB/Storage 직접 접근 금지** (API만 호출)
- **Auth/권한은 FastAPI가 단일 진실**
- 파일 업로드는 **API가 Presigned URL 발급 → 브라우저는 URL로 PUT 업로드**(스토리지 키 노출 없음)

---

## 2) docker-compose.dev.yml (Postgres DB명 earlflexflow)

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: earlflexflow
    ports: ["5432:5432"]
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d earlflexflow"]
      interval: 5s
      timeout: 3s
      retries: 30

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    command: ["redis-server", "--appendonly", "yes"]

  # Dev Storage: S3 호환(=외부 스토리지처럼 취급)
  minio:
    image: minio/minio:latest
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio12345
    command: ["server", "/data", "--console-address", ":9001"]
    ports:
      - "9000:9000" # S3 endpoint
      - "9001:9001" # MinIO Console
    volumes:
      - minio_data:/data

  # bucket 자동 생성(개발 편의)
  minio_init:
    image: minio/mc:latest
    depends_on: [minio]
    entrypoint: >
      /bin/sh -c "
      mc alias set local http://minio:9000 minio minio12345;
      mc mb -p local/earlflexflow || true;
      exit 0;
      "

  api:
    build:
      context: .
      dockerfile: services/api/Dockerfile
    ports: ["8000:8000"]
    env_file: .env.development
    environment:
      DATABASE_URL: postgresql://app:app@postgres:5432/earlflexflow
      REDIS_URL: redis://redis:6379/0

      S3_ENDPOINT_URL: http://minio:9000
      S3_ACCESS_KEY: minio
      S3_SECRET_KEY: minio12345
      S3_BUCKET: earlflexflow
      S3_REGION: us-east-1

      # FastAPI Auth(서버가 구현)
      AUTH_JWT_SECRET: dev-secret-change-me
      AUTH_ACCESS_TTL_MIN: "30"
      AUTH_REFRESH_TTL_DAYS: "14"
    depends_on:
      postgres:
        condition: service_healthy
      minio_init:
        condition: service_completed_successfully
      redis:
        condition: service_started

  worker:
    build:
      context: .
      dockerfile: services/worker/Dockerfile
    env_file: .env.development
    environment:
      DATABASE_URL: postgresql://app:app@postgres:5432/earlflexflow
      REDIS_URL: redis://redis:6379/0
      S3_ENDPOINT_URL: http://minio:9000
      S3_ACCESS_KEY: minio
      S3_SECRET_KEY: minio12345
      S3_BUCKET: earlflexflow
      S3_REGION: us-east-1
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
      minio_init:
        condition: service_completed_successfully

  console:
    build:
      context: .
      dockerfile: apps/console/Dockerfile
    ports: ["5173:5173"]
    volumes:
      - ./apps/console:/app
      - console_node_modules:/app/node_modules
    environment:
      VITE_API_BASE_URL: http://localhost:8000
      CHOKIDAR_USEPOLLING: "true"
      WATCHPACK_POLLING: "true"
    depends_on: [api]

volumes:
  pg_data:
  minio_data:
  console_node_modules:
```

---

## 3) Auth 설계 (FastAPI 구현)

권장 방식(단순 + 확장성):

- **Access Token(JWT)**: 짧은 TTL(예: 30분), 콘솔은 `Authorization: Bearer <token>`로 API 호출
- **Refresh Token**: **HttpOnly 쿠키**로 저장(콘솔 JS에서 접근 불가), `/auth/refresh`로 access 재발급
- API 보호 라우트는 `require_user` 미들웨어/디펜던시로 `user_id`, `roles`를 검증

기본 보안 옵션(개발 → 운영 확장):

- Refresh 쿠키: `HttpOnly`, `SameSite=Lax`, 운영 HTTPS에서 `Secure`
- 토큰/비밀번호는 로깅 금지
- Worker는 “유저 인증”이 아니라 “시스템 실행”만 담당(내부 job 실행)

---
