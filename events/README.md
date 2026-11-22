# 이벤트 / Events

CloudEvents 1.0 구조화 JSON. TTA ④ 초안의 기계용 정본입니다.

| 파일 / File | 내용 / Content |
|---|---|
| `envelope.v1.schema.json` | 봉투(`CloudEvent`): 필수 속성 + K-ZTOP 확장(`tenantid`·`requestid`·`sessionid`·`decisionid`·`policyrev`·`pepid`·`traceparent`·`sequence`) |
| `rules.v1.schema.json` | 검증 전용: 유형별 필수 확장(예: decision은 `decisionid`·`policyrev`)과 `type`↔`dataschema` 일치. 코드 생성에 안 씀 |
| `common.v1.schema.json` | 공통 `data` 필드 (TTA ④ 5.4) |
| `outcome`, `severity` | 공통 열거형 |
| `decision`, `enforcement`, `violation`, `authn`, `signal`, `change`, `sync`, `context` | 유형별 `data` 스키마 = `dataschema` 대상. 공통 필드를 펼쳐 담고 speccheck가 같은지 확인 |

- `type` = `kr.ztop.<유형>.v1`, `dataschema` = `https://github.com/k-ztop/spec/blob/main/events/<유형>.v1.schema.json` (SP-1).
- `sequence`는 20자리 0 채움 문자열, `source`(인스턴스)마다 1부터 (D60·D62).
- OCSF 1.9.0 매핑은 각 유형 스키마의 `description`에 적었습니다 (D51). 필드 단위 매핑은 1.0 내보내기 때 작성.
- `pii` 속성은 `hmac-sha256:<kid>:<base64url>`로 마스킹합니다 (D80).
