## 스킬이란

- **Skill = 재사용 가능한 실행 단위**
- 캠페인 그래프의 **노드**로 호출되고, 입력→출력을 만든다.

---

## 스킬 패키지 구성(최소)

- **Skill Index**: 목록/검색용 경량 메타
- **Skill Manifest(`SKILL.md`)**: 실행 선언(입출력/요구 자산/권한/플랫폼)
- **Bundle**: 프롬프트/코드/리소스(필요 시점에만 로드)

> 로딩은 **Progressive Loader: Index → Manifest → Bundle**

---

## Skill Manifest에 넣을 최소 필드

- `name`, `version`
- `inputs[]`, `outputs[]`
- `requires_assets[]` _(domain/type/scope/applies_as/required/select)_
- `permissions.allow/deny`
- `platforms_required[]` _(있으면)_
- `secrets_required[]` _(있으면)_
- `gates_required[]` _(있으면)_
- (권장) `timeout`, `retries`, `cost_hint`

---

## 스킬 범위/활성화(운영 필수)

- **Skill Scope**: `global / organization / project / user`
- **Skill Install**: 특정 스코프에 특정 버전 연결
- **Skill Enablement**: 스코프에서 사용 허용/차단(deny 우선)

> 해상도 기본: `user > project > organization > global`

---

## 스킬 타입(운영 관점 5종)

1. **Generate**: 생성
2. **Transform**: 변환/요약/정리
3. **Validate**: 정책/품질 검증
4. **Select**: 후보 중 선택(Selector Skill)
5. **Adapter**: 플랫폼 호출(수집/발행)

---

## 실행 시 스킬이 받는 입력(표준)

- `runtime_context` (org/mission/campaign, 시간, 비용한도, 플랫폼)
- `resolved_assets` (Asset Resolver가 주입)
- `secrets` (허용된 경우에만 순간 주입)
- `inputs` (그래프에서 전달된 데이터)

---

## 설계 원칙(짧게)

- 스킬은 **한 가지 책임**만
- 외부 API는 **Platform Adapter Skill**로만
- 정책/일관성은 **Asset(Constraint/Rule)** 로 통제
- “무엇을 참고할지”가 필요하면 **Resolver(topN) + Selector Skill**
- 컴파일 때 **버전/자산/권한을 고정**해 재현성 확보
