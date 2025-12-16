# 부록 D — 구현 스펙(스킬 매니페스트/리졸버)

## D1) SKILL.md 템플릿(표준)

### D1-1. 공통 템플릿(Frontmatter)

```yaml
---
name: <skill_name>
version: 1.0.0
type: <generate|transform|validate|select|adapter|asset_save>

description: "<짧은 한 줄 설명>"

inputs_schema:
  ref: "schemas/input.json" # 선택, 없으면 문서로만 관리
outputs_schema:
  ref: "schemas/output.json" # 선택

permissions:
  allow: [] # 아래 D2 권장값 참고
  deny:
    - system:unsafe

platforms_required: [] # 예: [kakao, email, instagram]
secrets_required: [] # 예: [kakao_access_token]
gates_required: [] # 예: [gate_teacher_approval]

requires_assets: [] # 아래 D1-2 참조

runtime_hints:
  timeout_ms: 60000
  retries: 1
  cost_hint: "low|medium|high"
  cache_ttl_sec: 0 # 0이면 캐시 없음
---
```

### D1-2. requires_assets 항목 스키마(권장)

```yaml
requires_assets:
  - key: brand_guideline
    domain: common
    type: brand_guideline
    kind: material
    class: content
    scope: organization
    applies_as: constraint
    required: true
    select: single # single|merge|topN
    top_n: 0
    tags: [] # 예: ["subject:korean", "grade:middle1"]

  - key: policy_ruleset
    domain: common
    type: policy_ruleset
    kind: material
    class: content
    scope: organization
    applies_as: validation_rule
    required: true
    select: merge # org + mission + campaign 규칙을 merge
    merge_strategy: overlay # overlay(좁은 scope가 덮어씀)|union
    tags: []

  - key: exemplars
    domain: education
    type: exemplar_post
    kind: exemplar
    class: content
    scope: organization
    applies_as: reference
    required: false
    select: topN
    top_n: 5
    tags: ["subject:<subject>"]
```

---

## D2) 스킬 타입별 권한 권장값(최소)

### Generate

- allow: `content:generate`, `asset:read`

### Transform/Normalize

- allow: `content:transform`, `asset:read`

### Validate

- allow: `asset:read`

### Select(Selector Skill)

- allow: `content:transform`, `asset:read`

### Asset Save

- allow: `asset:write`, `asset:read`

### Adapter(플랫폼 호출)

- allow: `platform:publish` 또는 `platform:collect`, `secrets:read`, `network:http`
- gates_required: 기본 권장(발행류)

---

## D3) 대표 스킬별 SKILL.md 예시 6개

### D3-1. generate_student_report (Generate)

```yaml
---
name: generate_student_report
version: 1.0.0
type: generate
description: "학생 데이터로 리포트를 생성한다."

permissions:
  allow: [content:generate, asset:read]
  deny: [system:unsafe]

requires_assets:
  - key: brand_guideline
    domain: common
    type: brand_guideline
    kind: material
    class: content
    scope: organization
    applies_as: constraint
    required: true
    select: single

  - key: report_template
    domain: education
    type: report_template
    kind: material
    class: content
    scope: organization
    applies_as: template
    required: false
    select: single

runtime_hints:
  timeout_ms: 60000
  retries: 1
  cost_hint: medium
---
```

### D3-2. validate_policy_compliance (Validate)

```yaml
---
name: validate_policy_compliance
version: 1.0.0
type: validate
description: "금지표현/톤/규정 준수 여부를 검증한다."

permissions:
  allow: [asset:read]
  deny: [system:unsafe]

requires_assets:
  - key: policy_ruleset
    domain: common
    type: policy_ruleset
    kind: material
    class: content
    scope: organization
    applies_as: validation_rule
    required: true
    select: merge
    merge_strategy: overlay
---
```

### D3-3. selector_pick_best_exemplars (Select)

```yaml
---
name: selector_pick_best_exemplars
version: 1.0.0
type: select
description: "후보 exemplar 중 현재 캠페인에 맞는 사례를 선택한다."

permissions:
  allow: [content:transform, asset:read]
  deny: [system:unsafe]

requires_assets:
  - key: exemplars
    domain: education
    type: exemplar_post
    kind: exemplar
    class: content
    scope: organization
    applies_as: reference
    required: false
    select: topN
    top_n: 8
---
```

### D3-4. save_curriculum_assets (Asset Save)

```yaml
---
name: save_curriculum_assets
version: 1.0.0
type: asset_save
description: "커리큘럼 결과물을 조직 자산으로 저장(버전업 포함)."

permissions:
  allow: [asset:write, asset:read]
  deny: [system:unsafe]

requires_assets:
  - key: curriculum_map_template
    domain: education
    type: curriculum_map_template
    kind: material
    class: content
    scope: organization
    applies_as: template
    required: false
    select: single
---
```

### D3-5. adapter_send_kakao_message (Adapter Publish)

```yaml
---
name: adapter_send_kakao_message
version: 1.0.0
type: adapter
description: "카카오 채널/알림톡으로 메시지를 발송한다."

permissions:
  allow: [platform:publish, secrets:read, network:http]
  deny: [system:unsafe]

platforms_required: [kakao]
secrets_required: [kakao_access_token]
gates_required: [gate_teacher_approval]
---
```

### D3-6. normalize_student_data (Transform)

```yaml
---
name: normalize_student_data
version: 1.0.0
type: transform
description: "학생 데이터를 표준 포맷으로 정규화한다."

permissions:
  allow: [content:transform]
  deny: [system:unsafe]

runtime_hints:
  timeout_ms: 20000
  retries: 0
  cost_hint: low
---
```

---

## D4) Asset Resolver 기본 규칙(결정론적)

### D4-1. 필터(탈락 조건)

- `org_id` 일치
- `domain/type` 일치
- `status=active`
- (있으면) 유효기간 통과
- (있으면) tags 매칭(부분 매칭 허용)

### D4-2. 정렬 우선순위(선택 순서)

1. `scope`: campaign > mission > organization
2. `pin`: pin된 asset_id/version 우선(있으면)
3. `tag_match_score` 높은 순
4. `version` 최신(semver)
5. `updated_at` 최신

### D4-3. select별 동작

- `single`: 1개 선택
- `topN`: 상위 N개 후보군 반환
- `merge`: 후보군을 `merge_strategy`로 병합

  - `overlay`: 좁은 scope가 넓은 scope를 덮어씀(권장: ruleset/constraint)
  - `union`: 합집합(키워드 목록 등)

### D4-4. 결과 고정(재현성)

- 컴파일 결과(Executable Graph)에 반드시 저장:

  - `resolved_asset_ids[]`, `versions[]`, `hashes[]`, `merge_strategy`

---

## D5) Resolver 추천 기본값(자산 유형별)

- `policy_ruleset` / `constraint` 계열: `select=merge`, `overlay`
- `template` 계열: `select=single`
- exemplar(이전 게시물/메일/블로그): `select=topN` + `Selector Skill`

---

## D6-1. 로딩 레벨 정의

- **Index**: 검색/추천/목록용 경량 메타(최소 필드만)
- **Manifest**: 실행 선언(`SKILL.md` 전체)
- **Bundle**: 프롬프트/코드/리소스(템플릿, 룰 파일, 샘플 등)

---

## D6-2. “어느 단계에서 무엇을 로드할 수 있는가”

### 1) Discover 단계(탐색/추천/목록)

- 허용 로드: **Index만**
- 금지: Manifest/Bundle 로드
- 결과: 후보 스킬 리스트(정렬/필터)

### 2) Graph Compilation 단계(컴파일)

- 허용 로드: **Index + Manifest**
- 금지: Bundle 로드 (원칙적으로)
- 해야 하는 일:

  - Skill Enablement/Scope 적용
  - permissions/platforms/secrets/gates 검증
  - requires_assets 해석 및 Asset Resolver 실행
  - Executable Graph 생성(스킬 버전/자산 버전/권한 고정)

- 결과: **Executable Graph** + “필요 Bundle 목록” 산출

### 3) Graph Execute 단계(실행)

- 허용 로드: **Bundle**
- 실행 규칙:

  - 노드 실행 직전 해당 스킬 Bundle을 로드(또는 캐시 히트)
  - Secrets는 노드 실행 순간 주입, 실행 후 폐기

- 결과: 수행 기록 저장

> 예외(허용): 컴파일 단계에서 Bundle 로드가 꼭 필요한 스킬은 `runtime_hints.requires_bundle_at_compile=true`로 명시해야 하며, 기본값은 false.

---

## D6-3. Progressive Loader API(권장 시그니처)

- `load_index(skill_name, version|range) -> SkillIndex`
- `load_manifest(skill_id) -> SkillManifest`
- `load_bundle(skill_id) -> SkillBundleRef | mounted_path`

---

## D6-4. 캐시 기본값(권장)

- **Index 캐시**: 24h (또는 레지스트리 갱신 이벤트로 무효화)
- **Manifest 캐시**: 1h (또는 version pin 시 무기한 캐시 가능)
- **Bundle 캐시**: 5~15m (실행 워커 로컬 캐시), 용량 LRU

---

## D6-5. 실패 처리 규칙(명확하게)

- Index 로드 실패: 스킬을 **후보에서 제외**
- Manifest 로드 실패: 컴파일 **실패**(원인: “스킬 선언 불가”)
- Bundle 로드 실패: 해당 노드 **실패**(재시도 가능), 그래프 정책에 따라 중단/스킵

---

## D6-6. 스킬이 Bundle을 “필수로” 요구하는 기준

Bundle 필수(실행 시):

- 코드 실행이 필요하거나
- 대용량 프롬프트/리소스 파일을 포함하거나
- 실행 시 로컬 파일 접근이 필요한 경우

Bundle 불필요(가능한 경우):

- Manifest에 `prompt_ref` 같은 외부 참조만으로 실행 가능하고
- 리소스 파일이 전혀 필요 없는 순수 선언형 스킬

---

## D6-7. 재현성 규칙(Executable Graph에 반드시 기록)

Executable Graph에는 항상 아래를 저장한다.

- `skill_name`, `skill_version`(또는 정확한 digest)
- `resolved_asset_ids + versions(+hashes)`
- `permissions_snapshot`
- `required_bundles[]`(skill_id 목록)

---
