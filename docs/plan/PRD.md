# PRD: EarlFlex Flow (국어/영어/수학 학원용 · 통합본)

## 0. 메타데이터

- 문서명: EarlFlex Flow PRD
- 버전: v0.3 (통합본)
- 작성일: 2025-12-16
- 기준 용어: 용어사전 v6.0

---

## 1) 비즈니스 목표

1. 사용자가 **Mission Type + Options**만 선택하면 캠페인이 자동 구성/실행되는 경험 제공
2. 조직별 자산(가이드/템플릿/사례) 축적으로 초개인화 품질 향상
3. 실행의 **추적/재현/통제(권한·게이트·시크릿)**로 신뢰 확보
4. 스킬 설치/활성화/스코프로 확장 가능한 생태계 기반 마련

---

## 2) 대상 사용자(초기)

- **국어/영어/수학 학원 강사/운영자(1~10인 팀)**
- 반복 업무

  - 주간 수업자료/숙제/공지
  - 학생 리포트/학부모 메시지
  - 시험 대비 패키지(개념/문항/오답)
  - 학원 홍보 콘텐츠(인스타/블로그/문자 등)
  - 커리큘럼/진도표 설계

---

## 3) 사용자/조직(IAM) 목표

### 3.1 핵심 요구

- 회원가입 후 **조직 생성**, 멤버 **초대**, 역할 기반 접근 제어
- 자산/시크릿/플랫폼 설정은 **조직 소유**
- (옵션) 프로젝트(Project)로 작업공간 분리

### 3.2 역할(최소)

- `Owner`: 결제/시크릿/정책 포함 전부
- `Admin`: 플랫폼 설정/시크릿/스킬 설치·활성화/자산 관리
- `Member`: 미션 생성·실행, 게이트 승인(정책으로 제한 가능)
- `Viewer`(선택): 조회 전용

---

## 4) 제품 컨셉

- 사용자는 Goal 문장을 길게 쓰지 않는다.
- **Mission Type 선택 → Options 입력 → Objective 자동 생성 → Campaign 자동 생성/실행**
- 실행은 스킬 기반 그래프:

  - `Campaign Graph` → `Graph Compilation` → `Executable Graph` → `Graph Runtime`

- 운영 데이터는 Asset으로 축적되고, 필요 시 `Asset Resolver / Selector Skill`로 재사용

---

## 5) 범위

### MVP In-Scope

1. 회원가입/로그인(Session)
2. 조직 생성/전환, 멤버 초대/역할 부여
3. 프로젝트(선택: 최소 구조)
4. 자산 업로드/저장(미디어/콘텐츠, material/exemplar)
5. 플랫폼 설정 + 시크릿 저장/주입
6. 스킬 시스템(Registry/Install/Enablement/Scope + Progressive Loader)
7. 미션 생성(타입/옵션) → 캠페인 생성 → 실행(게이트 포함)
8. 수행 기록(스킬/그래프) + 기본 화면

### Out-of-Scope (v1+)

- Provenance/Signing(서명/검증)
- 공개 스킬 마켓/결제/수익배분
- 전면 자동 최적화(self-evolve)

---

## 6) 온보딩/운영 플로우

### 6.1 온보딩(최소)

1. 회원가입/로그인
2. 조직 생성(기본 1개 자동 생성 가능)
3. (선택) 프로젝트 생성
4. 플랫폼 연결(Platform Settings) + 시크릿 저장(Secrets)
5. 기본 자산 업로드(brand guideline, policy ruleset, 템플릿/사례)
6. 첫 미션 실행

### 6.2 운영

- 멤버 초대/역할 변경
- 자산 추가/버전업, exemplar(성공 사례) 축적
- 스킬 설치/활성화(스코프별)
- 미션 반복 실행 및 성과 확인

---

## 7) Mission Type 초기 세트(5개) — 옵션 & Objective 템플릿

> 공통 설계 원칙: Mission Type은 **과목 중립형**, Options에 `subject=korean|english|math`를 필수 축으로 둔다.

### 7.1 Weekly Class Content (주간 수업 패키지)

- **필수 옵션**: `subject`, `grade`, `week_range`, `unit_or_topic`, `delivery_channels`
- **선택 옵션**: `tone`, 과목별(`genre/skills/problem_types` 등)
- **Objective**

  - Primary: `on_time_delivery_rate`
  - Secondary: `approval_rate`, `reuse_rate`

### 7.2 Student Report (학생 리포트/학부모 메시지)

- **필수 옵션**: `subject`, `student_scope`, `report_period`, `data_source`, `delivery_channels`
- **선택 옵션**: `tone`, `include_recommendations`
- **Objective**

  - Primary: `delivery_rate`
  - Secondary: `parent_response_rate`, `approval_rate`

### 7.3 Exam Prep Pack (시험 대비 패키지)

- **필수 옵션**: `subject`, `grade`, `exam_type`, `exam_window`, `scope_topics`
- **선택 옵션(과목별)**

  - 국어: `genre`, `writing_focus`
  - 영어: `skills`, `vocab_level`
  - 수학: `difficulty_mix`, `problem_types`

- **Objective**

  - Primary: `pack_completion_rate`
  - Secondary: `teacher_acceptance_rate`

### 7.4 Academy Marketing (학원 마케팅 패키지)

- **필수 옵션**: `subject(or all)`, `target_audience`, `channels`, `period`, `brand_tone`
- **선택 옵션**: `offer`, `region`, `creative_style`
- **Objective**

  - Primary: `content_publish_rate` (또는 생성 완료율)
  - Secondary: `engagement_rate`(가능 시), `inquiry_count`(가능 시)

### 7.5 Curriculum Builder (커리큘럼/진도표 설계)

- **필수 옵션**: `subject`, `grade`, `term`, `level_structure`, `weekly_sessions`
- **선택 옵션**: `materials`, `assessment_policy`
- **Objective**

  - Primary: `curriculum_ready_rate`
  - Secondary: `reuse_rate`, `consistency_score`

---

## 8) 기능 요구사항

### 8.1 인증/세션

- 이메일 또는 소셜 로그인
- 세션 유지/로그아웃

### 8.2 조직/멤버십/역할

- 조직 생성/수정/전환
- 초대 생성/수락/만료
- 멤버 목록/역할 변경
- 역할 기반 접근 제어 기본 정책

  - Admin+: 플랫폼 설정/시크릿/스킬 설치·활성화
  - Member: 미션/캠페인 생성·실행, 자산 업로드(정책에 따라)
  - Viewer: 조회

### 8.3 프로젝트(옵션)

- 프로젝트 생성/목록(최소)
- 향후 `Skill Scope=project`와 연결

### 8.4 자산(Asset)

- 업로드/저장/조회/아카이브
- 분류: `kind(material/exemplar)`, `class(media/content)`, `scope(org/mission/campaign)`, `applies_as`
- **국/영/수 확장 키(권장)**: `subject_tag`, (선택) `grade_tag`, `exam_tag`
- 저장 시 `org_id`(소유), `created_by_user_id` 기록

### 8.5 플랫폼/시크릿/권한

- Platform Settings CRUD(조직/프로젝트 기준)
- Secrets 저장/조회(권한 제한), 실행 시 **순간 주입**
- Runtime Permissions 표준 10개 액션 적용(컴파일+실행에서 차단)
- 외부 호출은 **Platform Adapter Skill**로만

### 8.6 스킬 시스템(5.9 기준)

- Skill Registry(버전 저장/조회)
- Progressive Loader(Index→Manifest→Bundle)
- Skill Scope: global/organization/project/user
- Skill Install: 스코프에 버전 연결
- Skill Enablement: 스코프에서 허용/차단(deny 우선)
- Skill Manifest 최소 필드:

  - inputs/outputs
  - requires_assets
  - permissions.allow/deny
  - platforms_required / secrets_required
  - gates_required

### 8.7 미션/캠페인/실행

- Mission Type 목록 제공(초기 5개)
- Mission 생성: Type+Options 저장, Objective 자동 생성
- Campaign 자동 생성 및 상태 관리
- Graph Compilation:

  - 스킬/자산/권한/플랫폼/시크릿 요구 검증
  - Executable Graph 생성(버전/자산/권한 고정)

- Graph Runtime:

  - 스킬 수행, 게이트 대기/재개
  - 수행 기록 저장

### 8.8 게이트(Gate)

- 승인 대기/승인/반려
- 승인 결과에 따라 실행 재개/중단

### 8.9 수행 기록/감사 로그

- Skill 수행 기록: 입력/출력/상태/비용/사용 자산/사용 권한
- Graph 수행 기록: 경로/상태/결과/게이트 이벤트
- 조직 감사 이벤트(최소): 자산 업로드, 시크릿 변경, 스킬 설치/활성화

---

## 9) 데이터 모델(개념)

### Identity/IAM

- `users`
- `organizations`
- `organization_memberships`(user_id, org_id, role)
- `organization_invitations`(org_id, email, role, status)
- `projects`(org_id)

### Execution

- `missions`(org_id, mission_type, options, objective, status, created_by)
- `campaigns`(org_id, mission_id, platform, window, budget, status)
- `campaign_graphs`, `executable_graphs`

### Skills

- `skill_versions`
- `skill_installs`(scope_type, scope_id, skill_version_id)
- `skill_enablements`(scope_type, scope_id, skill_name, enabled)

### Assets

- `assets`(org_id, domain, type, kind, class, scope, applies_as, version, payload, created_by)

### Platforms/Security

- `platform_settings`(org_id, project_id?, platform, config)
- `secrets`(org_id, key, encrypted_value, updated_by)

### Records

- `skill_execution_records`
- `graph_execution_records`
- `gate_events`
- (선택) `audit_events`

---

## 10) 비기능/보안 요구사항

- 테넌시: 모든 리소스에 `org_id` 강제
- Secrets: 암호화 저장 + 역할 제한 + 런타임 순간 주입
- 재현성: Executable Graph에 스킬/자산/권한 확정 값 저장
- 안전: 컴파일 단계 사전 검증 + 실행 단계 강제 차단
- 확장성: 스킬/자산/플랫폼 플러그인 형태로 추가 가능

---

## 11) 성공 지표(MVP)

- 가입 → 조직 생성 → 플랫폼 연결/자산 업로드 → 첫 미션 실행까지 전환율/시간
- 캠페인 완료율 / 실패율
- 게이트 “수정 없이 승인” 비율(approval_rate)
- 자산 재사용률(reuse_rate)
- 과목별 사용 분포(국/영/수)
- 팀 협업 지표(초대 수락률, 멤버 활동)

---

## 12) 리스크/대응

- 옵션 과다 → Mission Type 굵게(5~8), 필수 옵션 3~5로 제한
- 플랫폼/시크릿 누락 → 컴파일 실패 사유 + 해결 가이드 제공
- exemplar 선택 품질 → Resolver(topN)+Selector Skill 분리

---

## 13) 오픈 이슈

- 초기 플랫폼 범위(카톡/이메일/블로그/인스타) 우선순위
- 역할별 권한 매트릭스 확정(게이트 승인 권한 포함)
- 과목별 자산 타입 표준(최소 세트 확정)

---

좋아. 아래는 **PRD v0.3 부록(A/B)** 형태로, 바로 개발 티켓으로 쪼갤 수 있게:

- **A) Mission Type 5개별 기본 Campaign Graph(스킬 노드 구성)**
- **B) MVP 스킬 20개 패키지 리스트(Generate/Validate/Adapter/Selector/Transform)**

로 정리했어. (5.9/6.0 용어 준수)

---
