# EarlFlex Flow 통합 스펙+스택 v1 (MVP)

## 1) 전체 아키텍처 한 줄

**React(Vite) 콘솔**에서 조직/자산/스킬/미션을 관리하고 →
**FastAPI(Control Plane)**가 미션/캠페인/컴파일을 처리하고 →
**Worker(Data Plane)**가 Executable Graph를 실행(스킬 수행, Gate, Adapter 호출)하며 →
**Supabase(Postgres+RLS+Storage)**에 모든 상태/자산/기록/번들을 저장한다.

---

## 2) 핵심 스택(확정안)

### Frontend Console

- **React + Vite (SPA)**
- Routing: `react-router`
- Data fetching/state: `@tanstack/react-query`
- UI: Tailwind + shadcn/ui(선택)

### Auth / Identity

- **Supabase Auth**
- 콘솔에서 로그인 → **Supabase JWT(Access Token)** 발급
- API 호출 시 헤더: `Authorization: Bearer <supabase_access_token>`

### Database / Storage / Realtime

- **Supabase Postgres + RLS**
- **Supabase Storage**

  - media assets (이미지/영상/파일)
  - skill bundle(zip)

- (선택) Supabase Realtime

  - gate_events, execution 상태 구독 (MVP는 폴링도 OK)

### Control Plane (API)

- **FastAPI (Python)**
- 역할:

  - IAM(조직/멤버십/초대) 보조 로직
  - Asset/Skill/Mission/Campaign CRUD
  - **Graph Compilation**(Index+Manifest만 로드)
  - Gate 승인 API
  - Execution 조회 API

### Data Plane (Runtime Worker)

- **Python Worker 프로세스**
- 역할:

  - **Graph Execute**(Executable Graph 수행)
  - 스킬 실행, 재시도/실패 처리
  - **Bundle은 실행 직전 로드**
  - Secrets 순간 주입(Adapter만)
  - Gate 대기/재개

### Queue / Background

- **Redis + RQ 또는 Celery** (MVP 단순성 기준 RQ 추천)
- FastAPI가 “execute job” enqueue
- Worker가 job 소비

### Graph/Agent Framework

- **LangGraph**
- Campaign Graph(템플릿) → Executable Graph(고정) → Runtime 실행 모델로 사용

---

## 3) 보안/권한(필수 규칙)

- 멀티테넌시: 모든 테이블에 `org_id` 필수 + RLS 강제
- Secrets:

  - DB 암호화 저장
  - `Admin 이상`만 CRUD
  - 실행 시 **Adapter 스킬에만** 순간 주입

- Runtime Permissions 최소 권한 모델:

  - Generate 스킬은 publish 금지
  - Adapter만 `platform:publish`, `secrets:read`, `network:http` 가능

- 발송류(Adapter)는 기본 **Gate 필수**

---

## 4) Progressive Loader(강제 규칙 D6)

- **Discover(목록/추천): Index만 로드**
- **Compile: Index + Manifest만 로드**
- **Execute: Bundle 로드**
- Bundle 컴파일 로드 금지(기본). 예외는 매니페스트 힌트로만 허용.

---

## 5) MVP 도메인/기능 구성(제품 기능 ↔ 시스템 구성)

- IAM: User/Org/Membership/Invitation (+Role)
- Assets:

  - material/exemplar
  - media/content
  - scope(org/mission/campaign)
  - applies_as(constraint/template/reference/validation_rule)
  - subject_tag(korean/english/math)

- Skills:

  - Registry/Install/Enablement/Scope
  - SKILL.md(Manifest) 기반 실행 선언

- Missions/Campaigns:

  - Mission Type 5개
  - Campaign Graph 템플릿 선택
  - Compile → Executable Graph 생성(버전/자산/권한 고정)

- Runtime:

  - Skill/Graph 수행 기록
  - Gate 이벤트(승인/반려)

---

## 6) 배포 형태(권장)

- **Console(React/Vite)**: 정적 호스팅(Cloudflare Pages/Netlify/Vercel)
- **FastAPI**: 컨테이너 배포(Render/Railway/Fly.io/EC2 등)
- **Worker**: FastAPI와 분리된 컨테이너(같은 Redis 사용)
- **Redis**: Managed Redis 또는 컨테이너

---

## 7) 리포지토리/서비스 분리(권장 구조)

- `apps/console` (React/Vite)
- `services/api` (FastAPI)
- `services/worker` (Python worker + LangGraph runtime)
- `packages/shared` (타입/스키마/권한 문자열/공통 모델)

---

## 8) MVP 운영 방식(실시간)

- Gate/Execution 상태:

  - 1차: 콘솔 폴링(간단)
  - 2차: Supabase Realtime 구독으로 업그레이드

---
