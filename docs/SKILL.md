# Earl Flex Skill 설계 문서 v0.1

이 문서는 Earl Flex에서 **Skill(스킬)**을 “설치·버전관리·컴파일·실행” 가능한 단위로 만들기 위한 **패키징/매니페스트/로딩/권한/자산 리졸빙/게이트** 설계를 정리한다. 핵심 원칙은 **Progressive Loader(Index→Manifest→Bundle)**와 **컴파일 시 재현성 고정(Executable Graph)**이다.

---

## 1) 목표와 범위

### 목표

- 스킬을 **배포 단위(Skill Package)**로 관리하고, **버전 고정**을 통해 실행 재현성을 보장한다.
- 실행 비용/보안/성능을 위해 **Index→Manifest→Bundle**로 점진 로딩한다.
- 그래프 컴파일 단계에서 **권한/플랫폼/시크릿/게이트/자산 요구**를 검증하고, **Executable Graph를 생성**한다.

### 비목표(초기)

- 스킬 코드 런타임(샌드박싱/격리) 고도화는 후순위.
- 스킬 마켓플레이스(외부 배포/유료화)는 후순위.

---

## 2) 핵심 개념

| 개념               | 정의                                                      |
| ------------------ | --------------------------------------------------------- |
| Skill Package      | 스킬 배포/설치 단위(폴더/ZIP)                             |
| Skill Index        | 목록/검색용 경량 메타                                     |
| Skill Manifest     | 실행 선언 메타데이터(`SKILL.md`)                          |
| Progressive Loader | Index→Manifest→Bundle 단계 로딩                           |
| Skill Registry     | 설치 가능한 스킬/버전 저장소                              |
| Executable Graph   | 컴파일 결과물. 스킬/자산/권한 스냅샷을 고정해 재현성 보장 |

---

## 3) 시스템 내 위치(컨트롤 플레인/데이터 플레인)

- **API(Control Plane)**: 스킬 CRUD, Graph Compilation(Index+Manifest만 로드), Gate 승인 API
- **Worker(Data Plane)**: Executable Graph 수행, Bundle은 실행 직전 로드, Secrets 순간 주입, Gate 대기/재개

---

## 4) 스킬 패키지 파일/폴더 구조

권장 구조(레포 기준):

```text
skills/
  <skill_name>/
    index.json          # Skill Index (경량 메타)
    SKILL.md            # Skill Manifest (실행 선언)
    schemas/            # (선택) I/O 스키마
      input.json
      output.json
    bundle/             # Skill Bundle (코드/프롬프트/리소스)
      main.py
      prompts/
      resources/
```

- 로딩 레벨 정의: Index / Manifest / Bundle
- 단계별 허용 로드: Discover(Index), Compile(Index+Manifest), Execute(Bundle)

---

## 5) `SKILL.md` 표준(Manifest)

### 5.1 공통 Frontmatter 템플릿

표준 템플릿은 아래 필드를 가진다.

```yaml
---
name: <skill_name>
version: 1.0.0
type: <generate|transform|validate|select|adapter|asset_save>

description: "<짧은 한 줄 설명>"

inputs_schema:
  ref: "schemas/input.json" # 선택
outputs_schema:
  ref: "schemas/output.json" # 선택

permissions:
  allow: []
  deny:
    - system:unsafe

platforms_required: [] # 예: [kakao, email]
secrets_required: [] # 예: [kakao_access_token]
gates_required: [] # 예: [gate_teacher_approval]

requires_assets: [] # 아래 5.2 참고

runtime_hints:
  timeout_ms: 60000
  retries: 1
  cost_hint: "low|medium|high"
  cache_ttl_sec: 0
---
```

### 5.2 `requires_assets` 스키마

자산 요구는 `single|merge|topN` 선택 모드를 갖는다.

- `single`: 1개 선택
- `topN`: 후보 N개 반환(후속 Selector Skill이 최종 선택)
- `merge`: 후보군을 병합(`overlay|union`)

---

## 6) 스킬 타입과 최소 권한 모델

스킬 타입별 권장 allow(최소)

- **Generate**: `content:generate`, `asset:read`
- **Transform**: `content:transform`, `asset:read`
- **Validate**: `asset:read`
- **Select**: `content:transform`, `asset:read`
- **Asset Save**: `asset:write`, `asset:read`
- **Adapter(플랫폼 호출)**: `platform:*`, `secrets:read`, `network:http` + 발행류는 Gate 권장

추가 보안 규칙(런타임):

- Generate 스킬은 publish 금지, **Adapter만** publish/secrets/http 허용
- Secrets는 DB 암호화 저장 + 실행 시 **Adapter에만 순간 주입**

---

## 7) Progressive Loader 설계

### 7.1 단계별 로딩 규칙(강제)

- Discover: Index만
- Compile: Index + Manifest만(원칙적으로 Bundle 금지)
- Execute: Bundle 로드(노드 실행 직전, 캐시 가능)

예외: 컴파일 단계에서 Bundle이 꼭 필요하면 `runtime_hints.requires_bundle_at_compile=true`로만 허용(기본 false).

### 7.2 로더 API 시그니처(권장)

- `load_index(skill_name, version|range) -> SkillIndex`
- `load_manifest(skill_id) -> SkillManifest`
- `load_bundle(skill_id) -> SkillBundleRef | mounted_path`

### 7.3 캐시 권장값

- Index: 24h
- Manifest: 1h(버전 핀 시 더 길게 가능)
- Bundle: 5~15m(LRU)

### 7.4 실패 처리 규칙(필수)

- Index 로드 실패: 후보에서 제외
- Manifest 로드 실패: **컴파일 실패**
- Bundle 로드 실패: 해당 노드 실패(재시도/중단/스킵은 그래프 정책)

---

## 8) Skill Registry / Install / Enablement / Scope

PRD 기준 스킬 시스템 구성 요소

- Registry: 버전 저장/조회
- Install: 스코프에 특정 버전 연결
- Enablement: 스코프에서 허용/차단(deny 우선)
- Scope: `global/organization/project/user`

권장 데이터 모델(PRD 예시)

- `skill_versions`
- `skill_installs(scope_type, scope_id, skill_version_id)`
- `skill_enablements(scope_type, scope_id, skill_name, enabled)`

---

## 9) Graph Compilation에서 스킬이 처리되는 방식

컴파일 단계 해야 할 일

- Enablement/Scope 적용
- permissions/platforms/secrets/gates 검증
- requires_assets 해석 + Asset Resolver 실행
- Executable Graph 생성(스킬 버전/자산 버전/권한 고정)

Executable Graph에 반드시 저장할 것

- `skill_name`, `skill_version`(또는 digest)
- `resolved_asset_ids + versions(+hashes)`
- `permissions_snapshot`
- `required_bundles[]`

---

## 10) Asset Resolver 설계

### 10.1 결정론적 필터/정렬

필터(탈락 조건)와 정렬 우선순위

- 필터: org_id, domain/type, status=active, (있으면) 유효기간, tags 매칭
- 정렬: scope(campaign>mission>org) → pin → tag score → version(semver) → updated_at

### 10.2 select별 동작과 merge 전략

- `single`: 1개 선택
- `topN`: 후보 N개 반환
- `merge`: `overlay`(좁은 scope가 덮어씀) / `union`(합집합)

### 10.3 재현성 고정

컴파일 결과에 `resolved_asset_ids[]/versions[]/hashes[]/merge_strategy`를 저장해야 한다.

---

## 11) Gate/Secrets/Adapter 실행 규칙

- Gate: 승인 대기→승인/반려→재개/중단
- Adapter는 기본 Gate 권장(발송류)
- Secrets는 노드 실행 순간 주입 후 폐기(특히 Adapter)

Adapter SKILL.md 예시(카카오 발송)

- `permissions.allow: [platform:publish, secrets:read, network:http]`
- `platforms_required`, `secrets_required`, `gates_required`

---

## 12) 관측/감사(Records & Audit)

PRD 기준 저장 항목

- Skill 수행 기록: 입력/출력/상태/비용/사용 자산/사용 권한
- Graph 수행 기록: 경로/상태/결과/게이트 이벤트
- 감사 이벤트(최소): 자산 업로드, 시크릿 변경, 스킬 설치/활성화

---

## 13) 예시: 스킬 1개가 “표준”을 만족하는 체크리스트

1. `SKILL.md`에 type/permissions/requires_assets/platforms/secrets/gates 선언
2. 컴파일에서 Bundle 미로드 준수(Index+Manifest만)
3. Resolver 결과가 Executable Graph에 기록됨
4. Adapter면 publish+secrets+http + Gate 권장/필수 준수
5. 실행 시 Bundle은 노드 직전 로드, secrets는 순간 주입 후 폐기

---
