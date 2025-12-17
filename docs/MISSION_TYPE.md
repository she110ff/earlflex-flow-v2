아래는 **“Mission Type + (Campaign Graph Template / Objective Template)”**를 **설계 문서에 그대로 넣을 수 있게** 정리한 스펙이야. (Supabase 없이: **Postgres + Redis Queue + Worker + Object Storage** 전제)

---

# Mission Type & Templates 설계

## 1) 구성요소 정의

### 1. Mission Type

“무슨 워크플로우를 제공하는가”를 식별하는 **상위 제품 단위**.
Mission Type은 **입력 계약(Options Schema)**과 **기본 템플릿 선택자**를 가진다.

- 목적: UI 메뉴/권한/기본 템플릿 라우팅
- 산출: Campaign 생성 시 사용할 기본 템플릿 ID들

### 2. Campaign Graph Template

캠페인 실행 파이프라인의 **골격(DAG/State Machine)** 템플릿.
노드(스킬), 엣지(흐름), 게이트, 정책(retry/timeout/on_fail), 변형(채널별) 등을 정의한다.

- 목적: “어떤 스킬을 어떤 순서로 실행할지” 표준화
- 산출: Options가 바인딩된 Campaign Graph(원본)

### 3. Objective Template

캠페인 성공 기준을 정의하는 **KPI/측정/집계/성공 판정 템플릿**.

- 목적: “무엇을 성공으로 볼지” 표준화
- 산출: Campaign Objective(캠페인별 KPI 설정 인스턴스)

---

## 2) 관계 및 생성 흐름

```mermaid
flowchart TD
  MT[Mission Type\n(options_schema + default template ids)]
  CGT[Campaign Graph Template\n(nodes/edges/gates/policies/variants)]
  OT[Objective Template\n(kpis/windows/success rules)]
  OPT[Options\n(user input)]
  CG[Campaign Graph\n(template + options bound)]
  EG[Executable Graph\n(pinned skills/assets/bundles)]
  RUN[Worker Execute]

  MT --> CGT
  MT --> OT
  OPT --> CG
  CGT --> CG
  OT --> CG
  CG --> EG
  EG --> RUN
```

핵심 분리:

- **Graph Template = “어떻게 실행?”**
- **Objective Template = “성공이 뭔데?”**
- **Mission Type = “무슨 워크플로우 제공?”(템플릿 선택 + 입력 계약)**

---

## 3) 버전/ID 규칙(권장)

- `mission_type_id`: 고정 ID (`academy_marketing`, `weekly_class_content` 등)
- 템플릿 ID: 사람이 읽을 수 있는 규칙 권장

  - `graph_template_id`: `academy_marketing.graph.v1.default`
  - `objective_template_id`: `academy_marketing.obj.v1.default`

- 템플릿 버전: `template_version` (정수 또는 semver)

  - 템플릿은 “구성 변경”, 스킬은 “구현 변경”이라 수명이 다름 → **서로 버전 독립**

---

## 4) Postgres 데이터 모델(권장)

### 4.1 mission_types

| 컬럼                          | 타입        | 설명                        |
| ----------------------------- | ----------- | --------------------------- |
| mission_type_id (pk)          | text        | 예: `academy_marketing`     |
| name                          | text        | 표시명                      |
| description                   | text        | 설명                        |
| options_schema                | jsonb       | 입력 계약(JSON Schema 권장) |
| default_graph_template_id     | text        | 기본 그래프 템플릿          |
| default_objective_template_id | text        | 기본 오브젝티브 템플릿      |
| status                        | text        | `active/disabled`           |
| created_at/updated_at         | timestamptz |                             |

인덱스: `(status)`, `(default_graph_template_id)`

### 4.2 campaign_graph_templates

| 컬럼                   | 타입        | 설명                                     |
| ---------------------- | ----------- | ---------------------------------------- |
| graph_template_id (pk) | text        | 예: `academy_marketing.graph.v1.default` |
| mission_type_id (fk)   | text        | 어떤 미션 타입 소속인지                  |
| template_version       | int         | 템플릿 개정                              |
| graph_json             | jsonb       | nodes/edges/gates/policies/variants      |
| status                 | text        | `active/archived`                        |
| created_at/updated_at  | timestamptz |                                          |

인덱스: `(mission_type_id, status)`

### 4.3 objective_templates

| 컬럼                       | 타입        | 설명                                   |
| -------------------------- | ----------- | -------------------------------------- |
| objective_template_id (pk) | text        | 예: `academy_marketing.obj.v1.default` |
| mission_type_id (fk)       | text        | 소속                                   |
| template_version           | int         | 개정                                   |
| objective_json             | jsonb       | kpis/windows/success criteria          |
| status                     | text        | `active/archived`                      |
| created_at/updated_at      | timestamptz |                                        |

인덱스: `(mission_type_id, status)`

### 4.4 campaigns (캠페인 인스턴스)

| 컬럼                    | 타입        | 설명                                                   |
| ----------------------- | ----------- | ------------------------------------------------------ |
| campaign_id (pk)        | uuid        |                                                        |
| mission_type_id         | text        |                                                        |
| graph_template_id       | text        | 선택된 템플릿                                          |
| objective_template_id   | text        | 선택된 템플릿                                          |
| options_json            | jsonb       | 사용자 입력(원본)                                      |
| campaign_graph_json     | jsonb       | “Options 바인딩된 그래프(원본)”                        |
| objective_instance_json | jsonb       | “캠페인별 KPI 설정 인스턴스”                           |
| status                  | text        | `draft/compiled/running/waiting_gate/succeeded/failed` |
| created_at/updated_at   | timestamptz |                                                        |

### 4.5 executable_graphs (컴파일 산출물)

| 컬럼               | 타입        | 설명                                       |
| ------------------ | ----------- | ------------------------------------------ |
| exec_graph_id (pk) | uuid        |                                            |
| campaign_id (fk)   | uuid        |                                            |
| compiled_json      | jsonb       | pinned skills/assets/bundles/perm snapshot |
| created_at         | timestamptz |                                            |

---

## 5) 템플릿 JSON 스펙(최소)

### 5.1 Mission Type: options_schema (예시)

```json
{
  "type": "object",
  "required": ["target_audience", "channels", "period", "brand_tone", "offer"],
  "properties": {
    "target_audience": { "type": "string" },
    "channels": {
      "type": "array",
      "items": { "type": "string", "enum": ["kakao", "instagram", "email"] }
    },
    "period": {
      "type": "object",
      "required": ["start", "end"],
      "properties": {
        "start": { "type": "string" },
        "end": { "type": "string" }
      }
    },
    "brand_tone": { "type": "string" },
    "offer": { "type": "string" },
    "region": { "type": "string" },
    "subject": { "type": "string" }
  }
}
```

### 5.2 Campaign Graph Template: graph_json (예시)

```json
{
  "name": "Academy Marketing Default",
  "nodes": [
    {
      "id": "resolve_context",
      "skill": {
        "name": "resolve_brand_and_offer_context",
        "version_range": "^1.0.0"
      },
      "inputs": { "options": "{{graph.options}}" },
      "policies": { "timeout_ms": 60000, "retries": 1, "on_fail": "abort" }
    },
    {
      "id": "pick_exemplars",
      "skill": {
        "name": "selector_pick_best_exemplars",
        "version_range": "^1.0.0"
      },
      "inputs": { "context": "{{nodes.resolve_context.output.context}}" }
    },
    {
      "id": "generate_copy",
      "skill": {
        "name": "generate_marketing_copies_multi_channel",
        "version_range": "^1.0.0"
      },
      "inputs": {
        "context": "{{nodes.resolve_context.output.context}}",
        "exemplars": "{{nodes.pick_exemplars.output.selected}}",
        "channels": "{{graph.options.channels}}"
      }
    },
    {
      "id": "validate_policy",
      "skill": {
        "name": "validate_policy_compliance",
        "version_range": "^1.0.0"
      },
      "inputs": { "copies": "{{nodes.generate_copy.output}}" }
    },
    {
      "id": "gate_approval",
      "gate": { "name": "gate_marketing_approval" }
    },
    {
      "id": "save_package",
      "skill": {
        "name": "save_as_asset_content_package",
        "version_range": "^1.0.0"
      },
      "inputs": {
        "content": "{{nodes.generate_copy.output}}",
        "meta": "{{graph.options}}"
      }
    },
    {
      "id": "publish_kakao",
      "skill": {
        "name": "adapter_send_kakao_message",
        "version_range": "^1.0.0"
      },
      "when": { "contains": ["{{graph.options.channels}}", "kakao"] },
      "inputs": { "message": "{{nodes.generate_copy.output.kakao}}" }
    },
    {
      "id": "publish_email",
      "skill": { "name": "adapter_send_email", "version_range": "^1.0.0" },
      "when": { "contains": ["{{graph.options.channels}}", "email"] },
      "inputs": {
        "to": "{{graph.options.email_to}}",
        "subject": "{{nodes.generate_copy.output.email.subject}}",
        "body": "{{nodes.generate_copy.output.email.body}}"
      }
    }
  ],
  "edges": [
    ["resolve_context", "pick_exemplars"],
    ["pick_exemplars", "generate_copy"],
    ["generate_copy", "validate_policy"],
    ["validate_policy", "gate_approval"],
    ["gate_approval", "save_package"],
    ["save_package", "publish_kakao"],
    ["save_package", "publish_email"]
  ],
  "policies": { "default_timeout_ms": 60000, "default_retries": 1 }
}
```

### 5.3 Objective Template: objective_json (예시)

```json
{
  "kpis": [
    {
      "key": "publish_count",
      "label": "발행 수",
      "source": "internal.node_runs",
      "window": "campaign"
    },
    {
      "key": "send_success_rate",
      "label": "발송 성공률",
      "source": "internal.adapter_results",
      "window": "campaign"
    }
  ],
  "success_criteria": [
    { "expr": "publish_count >= 1" },
    { "expr": "send_success_rate >= 0.95" }
  ],
  "reporting": { "enabled": true, "format": "summary_json" }
}
```

---

## 6) 캠페인 그래프가 만들어지는 규칙(정확한 단계)

1. **Mission Type 선택**

- options_schema로 입력 검증

2. **템플릿 선택**

- 기본 템플릿 또는 사용자 선택(권한/스코프 정책 반영)

3. **Options 바인딩**

- `graph.options`에 options_json 저장
- 노드 입력의 `{{...}}` 참조식을 연결
- `when` 조건으로 채널 미선택 노드 비활성/제거

4. **컴파일(Executable Graph 생성)**

- 노드별 `skill.name + version_range` → 스코프 install/enablement로 **버전 확정**
- 스킬 Manifest(SKILL.md) 기반 요구사항 검증(권한/게이트/시크릿/자산)
- requires_assets → Asset Resolver로 자산 확정(ID/버전/해시)
- Skill Registry에서 bundle 참조(bucket/key/hash) 확정
- 결과를 `executable_graphs.compiled_json`에 저장

---
