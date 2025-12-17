# 1) Gate의 목적과 원칙

## 목적

- **사이드 이펙트(외부 발행/전송/결제/삭제 등)**를 “사람 승인” 또는 “정책 검증” 없이 실행하지 못하게 막는다.
- 실행을 **일시정지(PAUSE)** 시키고, 승인/반려에 따라 **재개(RESUME)** 또는 **중단(STOP)** 한다.

## 원칙

- Gate는 “안전장치”이므로 **미승인 = 기본 차단(deny by default)**.
- Gate는 **실행(run/execution) 단위로 기록**된다. (같은 미션이라도 실행이 다르면 별개)
- Gate 통과 전에는 **시크릿 주입/발행 호출 같은 위험 행동을 하지 않는다**.

---

# 2) Gate가 걸리는 지점(2가지)

## A. 명시적 Gate 노드

Campaign Graph에 `GATE` 노드가 들어있음.

- 예: `generate -> validate -> (GATE approve) -> publish`

## B. 암묵적 Gate 요구(스킬 매니페스트)

스킬이 `gates_required: [...]`로 “이 스킬은 승인 필요”를 선언함.

- 예: `adapter_publish_instagram`은 항상 `gates_required: [publish_approval]`

> 실무 추천: **사이드이펙트 adapter는 무조건 gates_required**로 보호.

---

# 3) 상태 머신(필수)

## 실행 상태(`graph_execution.status`)

- `QUEUED` : 실행 잡 대기
- `RUNNING` : 실행 중
- `WAITING_GATE` : Gate 승인 대기(멈춤)
- `COMPLETED` : 정상 종료
- `FAILED` : 실패(에러)
- `CANCELLED` : 운영자/사용자 중단
- (선택) `REJECTED` : Gate 반려로 종료(FAILED와 구분하고 싶을 때)

## Gate 상태(`gate_event.status`)

- `PENDING` : 승인 대기
- `APPROVED` : 승인
- `REJECTED` : 반려

---

# 4) 데이터 모델(권장 스키마)

## gate_events

| 필드               | 타입                 | 설명                                    |
| ------------------ | -------------------- | --------------------------------------- |
| id                 | uuid                 | PK                                      |
| org_id             | uuid                 | 조직                                    |
| graph_execution_id | uuid                 | 실행 단위                               |
| gate_key           | text                 | 예: `publish_approval`                  |
| status             | enum                 | PENDING/APPROVED/REJECTED               |
| requested_by       | uuid                 | 요청자                                  |
| requested_at       | timestamptz          | 요청 시간                               |
| decided_by         | uuid nullable        | 승인/반려자                             |
| decided_at         | timestamptz nullable | 결정 시간                               |
| comment            | text nullable        | 코멘트/사유                             |
| context            | jsonb                | UI/감사용(노드, 스킬, 미리보기 자산 등) |

**중복 방지(강추)**

- 유니크: `(graph_execution_id, gate_key)`
- 같은 실행에서 동일 gate_key는 **1번만** 대기시키기(중복 PENDING 방지)

## graph_execution_records (또는 executions)

| 필드             | 타입          | 설명                         |
| ---------------- | ------------- | ---------------------------- |
| id               | uuid          | 실행 ID                      |
| status           | enum          | 위 상태                      |
| current_node_id  | text          | 현재 노드                    |
| checkpoint       | jsonb         | 재개용 스냅샷(워크플로 상태) |
| waiting_gate_key | text nullable | 어떤 게이트 대기인지         |
| updated_at       | timestamptz   | 갱신                         |

---

# 5) 실행 플로우(시퀀스)

## 5-1. 실행 시작

1. 사용자가 실행 클릭
2. FastAPI가 `execution` 레코드 생성(`QUEUED`)
3. FastAPI가 Redis에 `execute_graph(execution_id)` enqueue
4. Worker가 잡을 소비 → `RUNNING` 전환 → 그래프 실행

## 5-2. Worker가 Gate를 만나면(PAUSE)

Worker는 “다음 액션” 직전에 gate 체크:

- gate_keys 산출:

  - 그래프가 Gate 노드면 그 gate_key
  - 스킬 노드면 skill_manifest.gates_required

**미승인일 때**

1. `gate_events`에 `(execution_id, gate_key, PENDING)` upsert
2. `execution.status = WAITING_GATE`, `waiting_gate_key=gate_key`, `checkpoint` 저장
3. Worker는 **즉시 종료(return)** (다음 노드로 진행 금지)

## 5-3. 승인/반려(DECIDE)

1. 승인자가 콘솔에서 approve/reject
2. 콘솔 → FastAPI 승인 API 호출
3. FastAPI는 `gate_events.status`를 APPROVED/REJECTED로 변경(+ decided_by/at/comment)

## 5-4. 재개(RESUME) 또는 중단(STOP)

### 승인(approve)

- 추천 방식: FastAPI가 Redis에 `resume_graph(execution_id)` enqueue
- Worker는 checkpoint에서 복원 후 다시 gate 체크 → 통과하면 `RUNNING`으로 이어서 실행

### 반려(reject)

- FastAPI가 `execution.status = FAILED(or REJECTED)`로 종료 처리
- Worker 재개 잡은 enqueue 하지 않음(또는 enqueue 되더라도 worker가 status 보고 즉시 종료)

---

# 6) FastAPI API 설계(권장)

## Gate 결정

- `POST /executions/{id}/gates/{gate_key}/approve`
- `POST /executions/{id}/gates/{gate_key}/reject`

요청 바디(예)

```json
{ "comment": "문구 수정 후 발행하세요" }
```

승인 API 내부 동작(요약)

1. 권한 체크(승인 권한)
2. gate_events 업데이트
3. execution이 WAITING_GATE이면 `resume_graph` enqueue(approve 시)
4. 응답: 최신 execution 상태 + gate 목록

## 조회

- `GET /executions/{id}` (status, current_node, waiting_gate_key)
- `GET /executions/{id}/gates` (gate_events 리스트)

---

# 7) Worker 구현 규칙(중요)

## idempotency(중복 실행 방지)

- `resume_graph`/`execute_graph`는 **여러 번 들어와도 안전**해야 함.
- Worker 시작 시:

  - execution.status가 `COMPLETED/FAILED/CANCELLED`면 즉시 종료
  - `WAITING_GATE`면 승인 여부 확인 후만 진행

- gate_events upsert로 **PENDING 중복 생성 방지**

## pre/post gate 권장 규칙

- **사이드이펙트 adapter는 “실행 전(pre)” gate**가 원칙
  (승인 전에는 publish/send 결코 호출하지 않음)
- 생성/변환 스킬은 “실행 후(post)” gate도 가능
  (결과를 저장해 미리보기 제공 → 승인되면 다음 단계 진행)

> 이 규칙을 “skill type별 default gate 위치”로 문서화하면 운영 사고가 확 줄어.

## 시크릿/외부 호출

- 승인 전에는 시크릿을 주입하지 않는 구조가 안정적
- adapter 실행 순간에만 시크릿을 로드하고 즉시 폐기

---

# 8) UI/운영 포인트

## 콘솔 화면에 필요한 정보

- “대기 중인 gate_key”
- 승인 요청 시간/요청자
- 미리보기(context.preview_asset_id 등)
- 승인/반려 코멘트 기록

## 관측/감사 로그

- gate_events의 상태 변경은 반드시 audit log로 남김(누가/언제/왜)
- execution의 상태 전이도 기록(특히 RUNNING → WAITING_GATE → RUNNING)

---

# 9) 권장 잡 타입(Redis Queue)

- `execute_graph(execution_id)`
- `resume_graph(execution_id)`

프레임워크는 **RQ든 Celery든 상관없고**, 중요한 건 “approve 시 resume을 enqueue” 하는 단순한 재개 메커니즘이야.

---
