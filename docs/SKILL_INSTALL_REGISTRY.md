# Skill 배포·레지스트리·실행 설계 문서

## 0. 요약

- **Registry(메타/버전/설치/활성화)**: PostgreSQL
- **Queue**: Redis(RQ/Celery 등)
- **Bundle 저장소**: S3 호환 Object Storage (AWS S3 / MinIO / R2 등)
- **방식 B**: Worker가 Object Storage에 **직접 접근(READ 전용 권한)**하여 `bundle.zip`을 내려받고, **로컬 캐시 + 해시 검증** 후 실행
- **Progressive Loader**: `Index → Manifest(SKILL.md) → Bundle(bundle.zip)` 단계 로딩

---

## 1. 목표와 비목표

### 목표

- 스킬을 **버전 고정** 가능한 설치 단위로 관리하고 실행 재현성 확보
- 실행 시 Bundle을 **필요할 때만 다운로드**하고, 캐시로 재다운로드 최소화
- Worker 권한을 **최소화(READ-only, prefix 제한)**하고, Bundle 무결성(sha256) 검증

### 비목표

- 언어별 런타임 샌드박스/격리 심화(추후)
- 외부 마켓플레이스 유통(추후)

---

## 2. 구성 요소

```mermaid
flowchart LR
  U[Console/Operator] --> API[Control Plane API]
  API --> PG[(PostgreSQL\nSkill Registry)]
  API --> Q[(Redis Queue)]
  W[Worker] --> Q
  W --> PG
  W --> OS[(Object Storage\nS3-compatible)]
```

- **Control Plane API**: 스킬 등록/배포/설치/활성화, 그래프 컴파일, 실행 요청 발행
- **PostgreSQL**: `skill_versions`, `skill_installs`, `skill_enablements` + 실행/감사 로그
- **Worker**: 큐에서 작업을 가져와 그래프 실행, Bundle 직접 다운로드/캐시/실행
- **Object Storage**: `bundle.zip` 저장(불변)

---

## 3. Skill Package 표준 구조

레포(개발) 구조:

```text
skills/
  <skill_name>/
    index.json
    SKILL.md
    schemas/               # optional
      input.json
      output.json
    bundle/
      main.py
      prompts/
      resources/
```

배포(런타임) 관점:

- `index.json`, `SKILL.md` → **Postgres Registry에 저장**
- `bundle/` → **bundle.zip 생성 후 Object Storage 업로드**

---

## 4. Object Storage 레이아웃 규칙 (불변/Immutable)

버킷/키 규칙:

```text
bucket: skill-bundles
  <skill_name>/<version>/bundle.zip
  <skill_name>/<version>/bundle.sha256   # optional
```

규칙:

- 동일 `<skill_name>/<version>` 경로의 `bundle.zip`은 **절대 덮어쓰지 않음**
- 수정이 필요하면 반드시 **버전 증가(semver)** 후 새 경로로 업로드

---

## 5. Registry(Postgres) 데이터 모델

### 5.1 skill_versions (버전 메타)

필수 컬럼(권장):

- `skill_version_id (uuid pk)`
- `skill_name (text)`
- `version (text, semver)`
- `index_json (jsonb)`
- `manifest_text (text)` ← `SKILL.md` 원문(또는 frontmatter+본문)
- `manifest_hash (text)` ← `sha256(manifest_text)`
- `bundle_bucket (text)` ← `skill-bundles`
- `bundle_key (text)` ← `<name>/<version>/bundle.zip`
- `bundle_hash (text)` ← `sha256(bundle.zip)`
- `created_at`, `created_by`

### 5.2 skill_installs (스코프별 설치/버전 핀)

- `scope_type` : `global | organization | project | user`
- `scope_id`
- `skill_name`
- `skill_version_id` 또는 `pinned_version`

### 5.3 skill_enablements (스코프별 활성/비활성)

- `scope_type`, `scope_id`, `skill_name`
- `enabled (boolean)`
- 적용 규칙: “상위→하위 스코프” 순서로 평가하되 **deny 우선**(enabled=false가 있으면 차단)

---

## 6. Progressive Loader 동작(핵심)

### 6.1 단계별 로딩

- **Discover**: `index_json`만 조회(검색/추천)
- **Compile**: `index_json + manifest_text`만 조회(권한/요구자산/게이트 검증, Bundle 다운로드 금지)
- **Execute**: Worker가 `bundle.zip` 다운로드/캐시/실행

### 6.2 Worker 캐시 규칙

- 캐시 키: `(skill_name, version, bundle_hash)`
- 캐시 위치(예): `/var/cache/earlflex/skills/<name>/<version>/<bundle_hash>/`
- 정책: `LRU + TTL(예: 5~15분)` + 디스크 상한(예: 5GB)
- 재사용 조건: **bundle_hash 일치** 시만 재사용

---

## 7. 방식 B: Worker의 Object Storage 직접 접근

### 7.1 접근 방식

Worker는 S3 호환 API로 `GET skill-bundles/<name>/<version>/bundle.zip`을 직접 수행한다.

권장 인증 옵션:

1. **AWS**: IAM Role(EC2/ECS/EKS) + Instance Profile / IRSA
2. **범용 S3 호환**: Access Key/Secret(단, 반드시 Secrets Manager/환경변수 주입 + 주기적 로테이션)

### 7.2 최소 권한 정책(중요)

- 허용: `s3:GetObject`, `s3:ListBucket`(가능하면 prefix 제한)
- 리소스 제한:

  - `bucket: skill-bundles`
  - `prefix: <allowed-skill-prefixes>` 또는 조직/환경 단위 prefix(가능하면)

예시(개념):

- `arn:...:bucket/skill-bundles`
- `arn:...:bucket/skill-bundles/*` 중에서도 `skill-bundles/<name>/*` 등으로 축소

### 7.3 무결성 검증

- 다운로드 후 `sha256(bundle.zip)` 계산
- Registry에 저장된 `bundle_hash`와 불일치 시:

  - **실행 금지**
  - 노드 실패 처리(재시도 정책에 따름)
  - 감사 로그 기록(“bundle_integrity_failed”)

---

## 8. 실행 시퀀스(컴파일→실행)

```mermaid
sequenceDiagram
  participant API as Control Plane API
  participant PG as Postgres(Registry)
  participant Q as Redis Queue
  participant W as Worker
  participant S3 as Object Storage

  API->>PG: skill_installs/enablements 확인
  API->>PG: skill_versions 조회(Index+Manifest)
  API->>PG: Graph Compile(자산/권한/게이트 검증)
  API->>Q: enqueue(executable_graph_id)

  W->>Q: dequeue(job)
  W->>PG: load executable_graph (skills pinned)
  W->>PG: read skill_versions(bundle_key, bundle_hash)
  W->>W: local cache check(bundle_hash)
  alt cache miss
    W->>S3: GET bundle.zip (direct)
    W->>W: sha256 verify == bundle_hash
    W->>W: extract/mount to cache
  end
  W->>W: run skill node (bundle entry)
  W->>PG: write run records / audit
```

---

## 9. 배포(릴리즈) 절차 표준

### 9.1 릴리즈 파이프라인(권장)

1. `skills/<name>/SKILL.md` 검증(스키마/권한/요구자산)
2. `skills/<name>/bundle/` → `bundle.zip` 생성
3. `sha256(bundle.zip)`, `sha256(manifest_text)` 계산
4. Object Storage 업로드: `skill-bundles/<name>/<version>/bundle.zip`
5. Postgres 업서트: `skill_versions`(index_json, manifest_text, bundle_key, bundle_hash)
6. 설치/활성화 반영: `skill_installs`, `skill_enablements`

### 9.2 롤백

- Storage 삭제로 롤백하지 않음
- `skill_installs`가 가리키는 버전을 이전 버전으로 되돌림(스코프 단위)

---

## 10. 운영 체크리스트

### 보안

- Worker S3 권한: **READ-only + prefix 제한**
- Access Key 사용 시: 반드시 로테이션(자동화) + 유출 감지(알람)
- Bundle 무결성 검증 실패 시: 즉시 실행 차단 + 감사 로그

### 성능/비용

- 캐시 hit율 모니터링(다운로드 횟수, 평균 다운로드 시간)
- bundle.zip 크기 상한(예: 20~50MB) 가이드
- LRU eviction/TTL 튜닝

### 관측

- 필수 로그:

  - `bundle_downloaded`, `bundle_cache_hit`, `bundle_integrity_failed`
  - 노드별 실행 시간/재시도/실패 원인

- 메트릭:

  - Cache hit ratio, 평균 실행시간, 평균 다운로드 시간, 실패율

---

## 11. 설계 결론(방식 B의 트레이드오프)

- 장점: 실행 시 API 의존 감소, 빠른 다운로드 경로, presigned 설계 불필요
- 단점: Worker에 Storage 접근 권한이 필요(운영/보안 부담 증가)
- 완화: **권한 최소화 + prefix 제한 + 무결성 검증 + 로테이션 + 감사로그**로 통제

---
