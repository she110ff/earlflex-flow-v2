# 부록 C — “각 스킬이 요구하는 권한/자산” 최소 규칙(요약)

- Generate 계열: `content:generate`, `asset:read`
- Validate 계열: `asset:read`
- Asset Save: `asset:write`
- Selector: `content:transform`(또는 내부 선택), `asset:read`
- Adapter(카톡/이메일): `platform:publish`, `secrets:read`, `network:http` + (GATE 권장)

---
