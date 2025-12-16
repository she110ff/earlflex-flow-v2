# 부록 A — Mission Type별 기본 Campaign Graph

표기 규칙

- `S:` = Skill
- `(GATE)` = Gate 지점
- `→` = 실행 흐름
- `[]` = 병렬 가능(Parallel)

## A1) Weekly Class Content (주간 수업 패키지)

**입력(Options)**: subject, grade, week_range, unit_or_topic, delivery_channels
**출력**: 수업 요약 + 숙제 + 학부모 공지(선택 채널)

**Graph**

1. S: `resolve_org_context` (asset: brand/policy)
2. S: `resolve_curriculum_context` (asset: curriculum_map, exemplar 참고 topN 가능)
3. S: `generate_weekly_lesson_summary`
4. S: `generate_homework_set`
5. S: `generate_parent_notice_message`
6. S: `validate_policy_compliance` (룰셋)
7. (GATE) `gate_teacher_approval`
8. [채널별]

   - S: `adapter_send_kakao_message` (platform: kakao, permission: platform:publish)
   - S: `adapter_send_email` (platform: email, permission: platform:publish)
   - 또는 S: `save_as_asset_content_package` (asset:write, 발송 없이 저장)

9. S: `record_metrics_basic` (완료/승인/발송 여부)

---

## A2) Student Report (학생 리포트/학부모 메시지)

**입력**: subject, student_scope, report_period, data_source, delivery_channels
**출력**: 학생별 리포트 + 처방 + 발송(옵션)

**Graph**

1. S: `collect_student_data` (data_source에 따라)
2. S: `normalize_student_data` (Transform)
3. S: `generate_student_report`
4. S: `generate_parent_message_from_report`
5. S: `validate_policy_compliance`
6. (GATE) `gate_teacher_approval` _(대량 발송이면 필수 권장)_
7. [채널별]

   - S: `adapter_send_kakao_message`
   - S: `adapter_send_email`
   - 또는 S: `save_student_report_asset`

8. S: `record_metrics_basic`

---

## A3) Exam Prep Pack (시험 대비 패키지)

**입력**: subject, grade, exam_type, exam_window, scope_topics
**출력**: 개념 요약 + 문항/연습 + 오답 포인트 + 운영 안내

**Graph**

1. S: `resolve_exam_scope` (옵션→범위 구조화)
2. S: `generate_concept_cheatsheet`
3. S: `generate_practice_set`
4. S: `generate_mistake_traps_and_tips`
5. S: `validate_quality_checks` (난이도/분량/커버리지)
6. S: `validate_policy_compliance`
7. (GATE) `gate_teacher_approval`
8. S: `save_exam_pack_asset` (asset:write)
9. (선택) S: `generate_distribution_message`
10. (선택) S: `adapter_send_kakao_message` / `adapter_send_email`

---

## A4) Academy Marketing (학원 마케팅 패키지)

**입력**: subject(or all), target_audience, channels, period, brand_tone
**출력**: 채널별 콘텐츠 묶음 + (예약/발행 옵션)

**Graph**

1. S: `resolve_brand_and_offer_context` (asset: brand_guideline, policy_ruleset, offer asset)
2. S: `resolver_marketing_exemplars_topN` (Asset Resolver: exemplar topN)
3. S: `selector_pick_best_exemplars` (Selector Skill)
4. S: `generate_marketing_copies_multi_channel` (채널별 캡션/본문/CTA)
5. (선택) S: `generate_creative_brief` (이미지 지시문/콘셉트)
6. (선택) S: `generate_image_assets` _(MVP에서 이미지 생성은 선택/후순위)_
7. S: `validate_policy_compliance`
8. (GATE) `gate_marketing_approval`
9. [채널별 발행/저장]

   - S: `adapter_publish_instagram_post`
   - S: `adapter_publish_blog_post` (네이버/티스토리 등은 초기엔 “저장”으로 대체 가능)
   - S: `adapter_send_kakao_message`
   - 또는 S: `save_marketing_package_asset`

10. S: `record_metrics_basic` (+ 가능하면 platform:collect)

---

## A5) Curriculum Builder (커리큘럼/진도표 설계)

**입력**: subject, grade, term, level_structure, weekly_sessions
**출력**: 커리큘럼 맵 + 주차별 진도표 + 평가 계획(조직 자산)

**Graph**

1. S: `resolve_curriculum_constraints` (시간/레벨/교재 등)
2. S: `generate_curriculum_map`
3. S: `generate_weekly_schedule`
4. S: `generate_assessment_plan`
5. S: `validate_curriculum_consistency` (누락/중복/현실성)
6. (GATE) `gate_curriculum_approval`
7. S: `save_curriculum_assets` (asset:write, versioning)
8. S: `record_metrics_basic`

---
