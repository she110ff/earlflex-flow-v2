# PRD v0.3 부록 E-1 — MVP 스킬 20개 SKILL.md 최소 선언

표기: `requires_assets`는 **key만** 보여주고, 실제 정의(domain/type/…)는 부록 D의 표준 스키마로 통일한다.

## 1) resolve_org_context

```yaml
---
name: resolve_org_context
version: 1.0.0
type: transform
permissions: { allow: [asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - {
      key: policy_ruleset,
      required: true,
      select: merge,
      merge_strategy: overlay,
    }
---
```

## 2) resolve_curriculum_context

```yaml
---
name: resolve_curriculum_context
version: 1.0.0
type: transform
permissions: { allow: [asset:read, content:transform] }
requires_assets:
  - { key: curriculum_map, required: false, select: single }
  - { key: exemplars_class_materials, required: false, select: topN, top_n: 5 }
---
```

## 3) resolve_exam_scope

```yaml
---
name: resolve_exam_scope
version: 1.0.0
type: transform
permissions: { allow: [content:transform, asset:read] }
requires_assets:
  - { key: exam_scope_template, required: false, select: single }
---
```

## 4) resolve_brand_and_offer_context

```yaml
---
name: resolve_brand_and_offer_context
version: 1.0.0
type: transform
permissions: { allow: [asset:read, content:transform] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - {
      key: policy_ruleset,
      required: true,
      select: merge,
      merge_strategy: overlay,
    }
  - { key: marketing_offer_asset, required: false, select: single }
---
```

---

## 5) generate_weekly_lesson_summary

```yaml
---
name: generate_weekly_lesson_summary
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - { key: lesson_summary_template, required: false, select: single }
---
```

## 6) generate_homework_set

```yaml
---
name: generate_homework_set
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: homework_template, required: false, select: single }
  - { key: curriculum_map, required: false, select: single }
---
```

## 7) generate_parent_notice_message

```yaml
---
name: generate_parent_notice_message
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - { key: notice_template, required: false, select: single }
---
```

## 8) generate_student_report

```yaml
---
name: generate_student_report
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - { key: report_template, required: false, select: single }
---
```

## 9) generate_parent_message_from_report

```yaml
---
name: generate_parent_message_from_report
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - { key: parent_message_template, required: false, select: single }
---
```

## 10) generate_concept_cheatsheet

```yaml
---
name: generate_concept_cheatsheet
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: cheatsheet_template, required: false, select: single }
  - { key: curriculum_map, required: false, select: single }
---
```

## 11) generate_practice_set

```yaml
---
name: generate_practice_set
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: practice_set_template, required: false, select: single }
  - { key: problem_style_guide, required: false, select: single }
---
```

## 12) generate_mistake_traps_and_tips

```yaml
---
name: generate_mistake_traps_and_tips
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: mistake_tips_template, required: false, select: single }
---
```

## 13) generate_marketing_copies_multi_channel

```yaml
---
name: generate_marketing_copies_multi_channel
version: 1.0.0
type: generate
permissions: { allow: [content:generate, asset:read] }
requires_assets:
  - { key: brand_guideline, required: true, select: single }
  - { key: marketing_copy_templates, required: false, select: single }
  - { key: marketing_exemplars, required: false, select: topN, top_n: 5 }
---
```

---

## 14) validate_policy_compliance

```yaml
---
name: validate_policy_compliance
version: 1.0.0
type: validate
permissions: { allow: [asset:read] }
requires_assets:
  - {
      key: policy_ruleset,
      required: true,
      select: merge,
      merge_strategy: overlay,
    }
---
```

## 15) validate_quality_checks

```yaml
---
name: validate_quality_checks
version: 1.0.0
type: validate
permissions: { allow: [content:transform] }
requires_assets:
  - { key: quality_check_rules, required: false, select: single }
---
```

## 16) validate_curriculum_consistency

```yaml
---
name: validate_curriculum_consistency
version: 1.0.0
type: validate
permissions: { allow: [content:transform, asset:read] }
requires_assets:
  - { key: curriculum_consistency_rules, required: false, select: single }
---
```

---

## 17) normalize_student_data

```yaml
---
name: normalize_student_data
version: 1.0.0
type: transform
permissions: { allow: [content:transform] }
requires_assets: []
---
```

---

## 18) save_as_asset_content_package

```yaml
---
name: save_as_asset_content_package
version: 1.0.0
type: asset_save
permissions: { allow: [asset:write, asset:read] }
requires_assets:
  - { key: content_package_schema, required: false, select: single }
---
```

## 19) save_curriculum_assets

```yaml
---
name: save_curriculum_assets
version: 1.0.0
type: asset_save
permissions: { allow: [asset:write, asset:read] }
requires_assets:
  - { key: curriculum_map_template, required: false, select: single }
---
```

---

## 20) selector_pick_best_exemplars

```yaml
---
name: selector_pick_best_exemplars
version: 1.0.0
type: select
permissions: { allow: [content:transform, asset:read] }
requires_assets:
  - { key: marketing_exemplars, required: false, select: topN, top_n: 8 }
---
```

---

## 21) adapter_send_kakao_message _(MVP 채널 1순위)_

```yaml
---
name: adapter_send_kakao_message
version: 1.0.0
type: adapter
permissions: { allow: [platform:publish, secrets:read, network:http] }
platforms_required: [kakao]
secrets_required: [kakao_access_token]
gates_required: [gate_teacher_approval]
requires_assets:
  - { key: kakao_message_profile, required: false, select: single }
---
```

> 참고: 부록 B에서는 “20개”로 끝내려 했지만, Exam Prep Pack Graph에 필요한 `generate_mistake_traps_and_tips`가 포함돼야 해서 **실제로는 21개**가 됐어.
> **선택지**: (a) `generate_mistake_traps_and_tips`를 `generate_concept_cheatsheet`에 흡수해 20개로 유지하거나, (b) 21개를 MVP로 인정.

---

# PRD v0.3 부록 E-2 — Mission Type 5개 Graph ↔ 스킬 ↔ 요구 자산 매핑

## E2-1) Weekly Class Content

| 단계 | 스킬                                        | 요구 자산 key                             |
| ---- | ------------------------------------------- | ----------------------------------------- |
| 1    | resolve_org_context                         | brand_guideline, policy_ruleset           |
| 2    | resolve_curriculum_context                  | curriculum_map, exemplars_class_materials |
| 3    | generate_weekly_lesson_summary              | brand_guideline, lesson_summary_template  |
| 4    | generate_homework_set                       | homework_template, curriculum_map         |
| 5    | generate_parent_notice_message              | brand_guideline, notice_template          |
| 6    | validate_policy_compliance                  | policy_ruleset                            |
| 7    | gate_teacher_approval                       | -                                         |
| 8    | adapter_send_kakao_message _(옵션)_         | kakao_message_profile                     |
| 9    | save_as_asset_content_package _(대체/기본)_ | content_package_schema                    |

## E2-2) Student Report

| 단계 | 스킬                                        | 요구 자산 key                            |
| ---- | ------------------------------------------- | ---------------------------------------- |
| 1    | normalize_student_data                      | -                                        |
| 2    | generate_student_report                     | brand_guideline, report_template         |
| 3    | generate_parent_message_from_report         | brand_guideline, parent_message_template |
| 4    | validate_policy_compliance                  | policy_ruleset                           |
| 5    | gate_teacher_approval                       | -                                        |
| 6    | adapter_send_kakao_message _(옵션)_         | kakao_message_profile                    |
| 7    | save_as_asset_content_package _(대체/기본)_ | content_package_schema                   |

> `collect_student_data`는 data_source가 외부 연동이면 추가 스킬이 필요해서 MVP 1차에서는 “수기 입력/CSV 업로드”로 처리하는 걸 권장.

## E2-3) Exam Prep Pack

| 단계 | 스킬                                | 요구 자산 key                              |
| ---- | ----------------------------------- | ------------------------------------------ |
| 1    | resolve_exam_scope                  | exam_scope_template                        |
| 2    | generate_concept_cheatsheet         | cheatsheet_template, curriculum_map        |
| 3    | generate_practice_set               | practice_set_template, problem_style_guide |
| 4    | generate_mistake_traps_and_tips     | mistake_tips_template                      |
| 5    | validate_quality_checks             | quality_check_rules                        |
| 6    | validate_policy_compliance          | policy_ruleset                             |
| 7    | gate_teacher_approval               | -                                          |
| 8    | save_as_asset_content_package       | content_package_schema                     |
| 9    | adapter_send_kakao_message _(옵션)_ | kakao_message_profile                      |

## E2-4) Academy Marketing

| 단계 | 스킬                                                | 요구 자산 key                                                  |
| ---- | --------------------------------------------------- | -------------------------------------------------------------- |
| 1    | resolve_brand_and_offer_context                     | brand_guideline, policy_ruleset, marketing_offer_asset         |
| 2    | selector_pick_best_exemplars _(Resolver topN 포함)_ | marketing_exemplars                                            |
| 3    | generate_marketing_copies_multi_channel             | brand_guideline, marketing_copy_templates, marketing_exemplars |
| 4    | validate_policy_compliance                          | policy_ruleset                                                 |
| 5    | gate_marketing_approval                             | -                                                              |
| 6    | save_as_asset_content_package _(기본)_              | content_package_schema                                         |
| 7    | adapter_send_kakao_message _(옵션)_                 | kakao_message_profile                                          |

## E2-5) Curriculum Builder

| 단계 | 스킬                                                                    | 요구 자산 key                             |
| ---- | ----------------------------------------------------------------------- | ----------------------------------------- |
| 1    | resolve_curriculum_context                                              | curriculum_map, exemplars_class_materials |
| 2    | generate_concept_cheatsheet _(커리큘럼 요약/구조 생성으로 재사용 가능)_ | cheatsheet_template, curriculum_map       |
| 3    | validate_curriculum_consistency                                         | curriculum_consistency_rules              |
| 4    | gate_curriculum_approval                                                | -                                         |
| 5    | save_curriculum_assets                                                  | curriculum_map_template                   |

> Curriculum Builder는 “전용 generate 스킬(예: generate_curriculum_map)”을 두면 더 깔끔하지만, MVP에서는 스킬 수를 줄이기 위해 재사용 형태로 묶어둔 버전이야.

---
