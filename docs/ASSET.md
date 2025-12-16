## 자산의 역할

- **Asset = 스킬이 쓰는 운영 데이터**

  - `constraint`(기준/정책)
  - `template`(출력 구조)
  - `reference`(참고 자료)
  - `validation_rule`(검증 규칙)

---

## 자산 구분(최소)

- **Asset Kind**: `material`(기반/재료) | `exemplar`(완성 사례/참조용)
- **Asset Class**: `media`(이미지/영상/오디오 파일) | `content`(게시물/이메일/블로그/문서)

---

## 자산 식별 키(검색/선택 기준)

- `domain` (education/promotion/advertising/messaging/development/membership/amusement/common)
- `type` (예: curriculum_map, post_template, policy_ruleset…)
- `scope` (`organization` | `mission` | `campaign`)
- `applies_as` (`constraint` | `template` | `reference` | `validation_rule`)

---

## 최소 필드(테이블/스키마)

- `asset_id`, `org_id`
- `domain`, `type`
- `kind`(material/exemplar), `class`(media/content)
- `scope`, `applies_as`
- `status`(draft/active/archived), `version`
- `payload`(jsonb: 본문/규칙/메타)
- `file_refs`(media면 스토리지 키/메타)
- `platform_meta`(content면 퍼머링크/플랫폼/발행일 등)
- `created_at`, `updated_at`

---

## 리졸버 선택 규칙(결정론적, 기본)

1. `org_id + domain + type` 일치
2. `status=active` + 유효기간 통과(있으면)
3. scope 우선: `campaign > mission > organization`
4. pin 있으면 pin 우선
5. tag/context 매칭 우선(있으면)
6. 최신 `version` 우선
7. 결과 `asset_id/version/hash`를 **Executable Graph에 고정**

---

## 완성형 자산(게시물 등) 처리 원칙

- Resolver는 **후보군 Top-N 구성**까지만 담당
- 최종 선택은 **Selector Skill**이 수행(성과/유사도/다양성 기준)

---
