# PRD v0.3 부록 B — MVP 스킬 20개 패키지 리스트

## B1) Core/Context (4)

1. `resolve_org_context` (brand/policy 불러오기)
2. `resolve_curriculum_context` (커리큘럼/단원 컨텍스트)
3. `resolve_exam_scope` (시험 범위 구조화)
4. `resolve_brand_and_offer_context` (마케팅 컨텍스트)

## B2) Generate (8)

5. `generate_weekly_lesson_summary`
6. `generate_homework_set`
7. `generate_parent_notice_message`
8. `generate_student_report`
9. `generate_parent_message_from_report`
10. `generate_concept_cheatsheet`
11. `generate_practice_set`
12. `generate_marketing_copies_multi_channel`

## B3) Validate (3)

13. `validate_policy_compliance` (금지표현/톤/규정)
14. `validate_quality_checks` (난이도/분량/커버리지)
15. `validate_curriculum_consistency` (누락/중복/현실성)

## B4) Transform/Normalize (1)

16. `normalize_student_data`

## B5) Asset Save (2)

17. `save_as_asset_content_package`
18. `save_curriculum_assets` _(버전업 포함)_

## B6) Selector (1)

19. `selector_pick_best_exemplars`

## B7) Platform Adapter (1+)

20. `adapter_send_kakao_message` _(초기 1순위 채널)_

> 이메일까지 MVP에 넣으면 Adapter 1개 추가: `adapter_send_email`
> 인스타 발행까지 넣으면 추가: `adapter_publish_instagram_post`
> (단, publish는 Gate+권한+시크릿 준비가 되어야 안전)

---
