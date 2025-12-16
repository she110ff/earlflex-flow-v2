## 플랫폼/권한 핵심 개념

- **Platform**: “어디에” 실행할지(외부 서비스 + 조직별 연결 설정)
- **Secrets**: “접속 키”(토큰/API Key). 자산/스킬에 저장 금지, 런타임이 필요할 때만 주입
- **Runtime Permissions**: “해도 되나/얼마나 되나”를 통제하는 실행 권한(캠페인/미션/조직 정책)

---

## 동작 흐름

1. 스킬 매니페스트가 요구사항 선언

   - 필요한 Platform / Secrets / Permissions / Gate

2. **그래프 컴파일**이 사전 검사

   - 설정/토큰/권한/게이트 충족 여부 확인 → 실행 그래프 확정

3. **그래프 수행** 시 런타임이 강제 집행

   - 해당 노드 실행 순간에만 토큰 주입, 권한 없으면 차단/게이트

---

## Runtime Permissions 표준 10개 (권장)

1. `content:generate`
2. `content:transform`
3. `asset:read`
4. `asset:write`
5. `platform:collect`
6. `platform:publish`
7. `platform:manage`
8. `secrets:read`
9. `network:http`
10. `system:unsafe` _(기본 deny)_

> 실무 핵심 3개: `platform:publish`, `secrets:read`, `network:http` (사고 방지 관문)

---

## 스킬 매니페스트 최소 필드(플랫폼/권한 관련)

- `platforms_required: [instagram]`
- `secrets_required: [instagram_access_token]`
- `permissions.allow: [...]`
- `permissions.deny: [...]`
- `gates_required: [gate_publish]` _(승인 필요 시)_

---

## 정책 적용 규칙(간단)

- **스킬은 “요구”**하고, **정책은 “허용/차단”**한다.
- 컴파일 단계: 불가능한 노드는 **실패** 또는 **대체(초안 저장 등)**
- 실행 단계: 권한 없으면 **즉시 차단**(재현/감사 가능)

---
