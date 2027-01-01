# K-ZTOP 공통 데이터 모델 (초안 0.9)

판단 API와 정책 관리 API, 이벤트가 주고받는 데이터의 모양을 설명합니다.
기계용 정본은 `data-model/*.v1.schema.json`(JSON Schema 2020-12)과 코드 목록 `data-model/catalog/*.yaml`입니다.

## 1. 작성 규칙

| 규칙 | 내용 |
|---|---|
| 파일 | `<snake_name>.v<N>.schema.json`. 루트 `title`(PascalCase)이 생성 코드의 타입 이름 |
| 필드 | snake_case. 서버만 쓰는 필드는 `readOnly`, 비밀값은 `writeOnly` |
| 확장 | 리소스의 `spec`은 모르는 필드를 막고, 접근 요청 엔터티와 이벤트 `data`는 모르는 필드를 허용(전방 호환) |
| 식별 | `$id`는 `https://github.com/k-ztop/spec/blob/main/data-model/<file>` |

## 2. 접근 요청 (AuthZEN)

| 스키마 | 필수 | 필드 |
|---|---|---|
| `access_evaluation_request` | `subject`, `resource`, `action` | + `context` |
| `access_subject` | `type`, `id` | `properties` |
| `access_resource` | `type`, `id` | `properties` |
| `access_action` | `name` | `properties` |
| `access_context` | - | `time`, `network_zone`, `ip`, `geo`, `pep_id`, `session_id`, `risk`, `session_expires_at`, `reauth_expires_at` |

엔터티 유형(`type`) 예: `user`, `service`, `device`, `workload`, `group`, `web_page`, `file`, `server`, `database`, `session` (`catalog/entity_types.yaml`).
행위(`name`) 예: `read`, `write`, `delete`, `execute`, `connect`, `download`, `upload`, `print` (`catalog/actions.yaml`).

## 3. 결정

| 스키마 | 내용 |
|---|---|
| `decision` | `decision`(참·거짓)과 `context` |
| `decision` `$defs/DecisionContext` | `decision_id`, `reason_codes`, `obligations`, `policy_revision`, `ttl`, `decision_token`, `result`, `context_snapshot_id`, `context_revisions` |
| `obligation` | `type`(필수), `params` |
| `decision_token_claims` | 허용 결정에 붙는 결정 토큰(JWT)의 클레임 |

### 3.1 의무 유형 (`catalog/obligation_types.yaml`)

| 유형 | PEP가 할 일 |
|---|---|
| `step_up` | 더 강한 인증 요구 |
| `session_ttl` | 세션 유지 시간 제한 |
| `mask` | 민감 값 가림 |
| `watermark` | 화면·문서에 워터마크 |
| `record` | 세션 기록 |
| `clipboard_block`, `download_block`, `upload_block`, `print_block` | 복사·내려받기·올리기·인쇄 막기 |

### 3.2 이유 코드 (`catalog/reason_codes.yaml`, 41개)

| 묶음 | 예 |
|---|---|
| 허용 | `ALLOW_POLICY`, `ALLOW_RESTRICTED`, `ALLOW_FAILSAFE` |
| 정책·등급 | `DENY_NO_POLICY`, `DENY_GRADE`, `DENY_GRADE_DISCONNECTED`, `DENY_CELL`, `DENY_NO_MODEL` |
| 인증·위험 | `STEP_UP_REQUIRED`, `DENY_LOA`, `DENY_RISK`, `DENY_TOKEN_INVALID` |
| 기기·네트워크·시간 | `DENY_DEVICE`, `DEVICE_NOT_MANAGED`, `DENY_NETWORK`, `DENY_TIME` |
| 집행 | `DENY_OBLIGATION_UNSUPPORTED`, `DENY_PDP_UNAVAILABLE`, `DENY_BLOCKED` |
| 속성 품질 | `EVAL_ATTRIBUTE_MISSING`, `EVAL_ATTRIBUTE_EXPIRED`, `STALE`, `UNKNOWN_ATTRIBUTE` |

전체 목록과 설명은 카탈로그 파일이 정본입니다. 기관은 정해진 규칙에 따라 코드를 더할 수 있습니다.

## 4. 리소스 봉투

정책 관리 API의 모든 리소스는 같은 봉투를 씁니다(`resource_envelope`).

```yaml
apiVersion: kr.ztop/v1
kind: PolicySet
metadata:
  tenant_id: default
  name: ps-main
  version: 7
spec:
  policies: [web-portal-grade]
  combining: deny-overrides
status: {}        # 서버가 채움
```

| 부분 | 내용 |
|---|---|
| `apiVersion` | `kr.ztop/v1` |
| `kind` | 리소스 종류 |
| `metadata` | `tenant_id`, `name`, `version`(수정할 때마다 증가) 등 (`object_meta`) |
| `spec` | 종류별 내용 |
| `status` | 서버가 채우는 상태 (`resource_status`, `resource_phase`) |

## 5. 정책 리소스

| kind | 스키마 | `spec` 필수 | `spec` 필드 |
|---|---|---|---|
| `Policy` | `policy` | `engine`, `language`, `source` | + `profile` |
| `PolicySet` | `policy_set` | `policies`, `combining` | + `profile_chain` |
| `PolicyModel` | `policy_model` | `framework`, `model_version`, `levels`, `subject_classes`, `matrix`, `allow` | + `title`, `base`, `read_only`, `default_class`, `response`, `decision_ttl_max`, `mapping` |

- `Policy`: 규칙 하나. 1순위 엔진은 OPA, 언어는 Rego.
- `PolicySet`: 정책 묶음과 결합 방식(예: `deny-overrides`). 게시 단위입니다.
- `PolicyModel`: 등급(`levels`)과 주체 유형(`subject_classes`)의 허용 표(`matrix`)로 판단 기준의 틀을 정합니다. 기본 모델은 N2SF형(등급 C·S·O), NIST형, K-ZTA형 세 가지이며 참조 구현의 `policies/models/`에 있습니다. 기관 모델은 기본 모델보다 엄격하게만 바꿀 수 있습니다.

## 6. 값 타입

| 스키마 | 내용 |
|---|---|
| `entity_ref` | 다른 엔터티를 가리키는 참조 |
| `n2sf_grade` | N2SF 등급 C·S·O |
| `loa` | 인증 수준 |
| `risk` | 위험점수(0~100, 높을수록 위험)와 근거 |
| `attribute_value` | 속성 값과 출처·유효 시간 |
| `localized_text` | 한국어·영어 글 |
| `bundle`, `bundle_content` | PDP가 받는 정책 번들(판·엔진·내용) |

## 부록 A. 적합성 시험 항목 (초안)

| ID | 항목 |
|---|---|
| T-DM-01 | 모든 예시(`examples/`)가 해당 스키마를 통과 |
| T-DM-02 | 리소스 `spec`의 모르는 필드는 검증 실패 |
| T-DM-03 | 접근 요청 엔터티의 모르는 속성은 받아들임 |
| T-DM-04 | 이유 코드·의무 유형은 카탈로그에 있는 값만 |
