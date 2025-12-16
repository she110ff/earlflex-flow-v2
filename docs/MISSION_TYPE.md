## 미션의 역할

- **Mission = 운영 단위(관리/추적/집계)**
- 사용자는 보통 **Mission Type + Options**를 고르고,
- 시스템은 이를 **캠페인 묶음 + Objective(KPI 세트)** 로 구체화한다.
- 실제 실행은 **Campaign**이 한다.

---

## 미션 구성 요소(최소)

- `mission_id`, `org_id`
- `mission_type` (템플릿 선택)
- `mission_options` (파라미터)
- `objective` (KPI/타깃/측정 창)
- `time_window` (start/end)
- `status` (집계 상태)
- `campaign_ids[]` (포함 캠페인)
- `created_at`, `updated_at`

---

## Mission Type & Options 설계 원칙

- Mission Type은 **굵게 6~12개**(템플릿 역할)
- Options는 2층:

  - **공통 옵션**: 기간/예산/채널/승인 방식/목표치(선택)
  - **타입별 옵션**: 학원 리포트면 “학생 범위/주기/톤”, 커리큘럼이면 “학년/단원/난이도” 등

- Mission Type이 **기본 Campaign Graph 템플릿 + 기본 Objective 템플릿**을 가진다.

---

## Objective 생성(미션에서 자동)

- `objective = (mission_type 기본 KPI 템플릿) + (options) + (platform metric mapping) + (learnings 보정)`
- Objective는 **미션에 저장**되고, 캠페인 메트릭을 **표준 KPI로 집계**한다.

---

## 미션 상태(캠페인 롤업, derived)

- Mission은 “실행 상태”가 아니라 **캠페인 상태 집계**로 결정
- 기본 규칙:

  - 모두 `Completed` → `Completed`
  - 하나라도 `Running/Waiting Gate` → `In Progress`
  - 핵심 캠페인 실패로 목표 불가 → `Failed`
  - 전부 `Cancelled` → `Cancelled`
  - 캠페인 미구성/전부 Draft → `Draft`

---

## 미션이 하는 일(딱 3가지)

1. **캠페인 생성/구성**(그래프 템플릿 적용)
2. **KPI(Objective) 정의/고정**
3. **성과 집계/학습 연결**(캠페인 메트릭을 미션 수준으로 합산)
