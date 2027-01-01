# K-ZTOP 공통 API 개요 (초안 0.9)

1차년도 공개판의 두 API, **판단 API(F1)**와 **정책 관리 API(정책 부분)**의 호출 규칙을 설명합니다.
기계용 정본은 `api/runtime/access.openapi.yaml`, `api/runtime/proto/ztop/access/v1/access.proto`, `api/mgmt/mgmt.openapi.yaml`, `api/common/`입니다.

## 1. 공통 규칙

| 항목 | 규칙 |
|---|---|
| 형식 | REST + JSON. API는 OpenAPI 3.1, 본문은 JSON Schema 2020-12 |
| 문자 | UTF-8 |
| 필드 이름 | snake_case |
| 시간 | RFC 3339 UTC (예: `2026-11-22T09:00:00Z`) |
| 식별자 | 리소스 이름은 소문자·숫자·`-`, 결정 ID 등은 UUID |
| 오류 | 관리 API는 RFC 9457 `application/problem+json` (3절), 판단 API는 AuthZEN 오류 문자열 (2.3절) |
| 버전 | 경로에 메이저 판(`/v1`). 필드 추가는 같은 메이저에서 하고, 받는 쪽은 모르는 필드를 무시 |
| 전송 | TLS 1.3 |
| 테넌트 | 접속 주소로 정함: 판단 `https://<tenant>.<server>`, 관리 `https://<tenant>-admin.<server>` |

## 2. 판단 API (F1)

OpenID AuthZEN 1.0을 따릅니다. PEP가 PDP에 "이 주체가 이 자원에 이 행위를 해도 되는가"를 묻습니다.

### 2.1 호출

| 호출 | 경로 | 하는 일 | 수준 |
|---|---|---|---|
| Evaluate | `POST /access/v1/evaluation` | 한 건 판단 | 필수 |
| Evaluations | `POST /access/v1/evaluations` | 여러 건 판단 | 필수 |
| 검색 | `POST /access/v1/search/subject`·`resource`·`action` | 허용되는 주체·자원·행위 찾기 | 선택 |
| PDP 정보 | `GET /.well-known/authzen-configuration` | PDP 메타데이터 | 필수 |
| 결정 토큰 키 | `GET /.well-known/jwks.json` | 결정 토큰 검증 공개키 | 필수 |
| 결정 토큰 폐기 | `POST /access/v1/token-revocations` | 세션·주체·토큰 ID 단위 폐기 | 초안 |

gRPC로는 `ztop.access.v1.AccessService`가 같은 정보를 주고받습니다.

### 2.2 요청

```json
{
  "subject":  {"type": "user", "id": "alice", "properties": {"device_id": "d-001"}},
  "resource": {"type": "web_page", "id": "/doc", "properties": {"n2sf_grade": "O"}},
  "action":   {"name": "read"},
  "context":  {"session_id": "s-123"}
}
```

| 필드 | 필수 | 내용 |
|---|---|---|
| `subject` | 예 | 주체: `type`·`id`, 속성 `properties` |
| `resource` | 예 | 자원: `type`·`id`, 속성(예: 등급 `n2sf_grade`) |
| `action` | 예 | 행위: `name`(예: `read`·`write`·`connect`) |
| `context` | 아니오 | 환경: 시간, 네트워크 구역, IP, 세션, PEP ID 등 |

필드 정의는 [공통 데이터 모델](data-model.md) 2절에 있습니다.

### 2.3 응답

```json
{
  "decision": true,
  "context": {
    "decision_id": "0193...",
    "reason_codes": ["ALLOW_POLICY"],
    "obligations": [{"type": "watermark"}],
    "policy_revision": "default:ps-main@7",
    "ttl": 300
  }
}
```

| 결과 | 응답 | HTTP |
|---|---|---|
| 허용 | `decision: true` (+ 의무) | 200 |
| 거부 | `decision: false` + 이유 코드 | 200 |
| 추가 인증 | `decision: false` + 의무 `step_up` | 200 |
| 오류 | 오류 문자열 (`text/plain`) | 400·401·403·500 |

- AuthZEN 규칙에 따라 **거부도 HTTP 200**입니다. 4xx·5xx는 판단이 아니라 호출의 실패입니다.
- PEP는 의무를 모두 집행할 수 있을 때만 허용을 씁니다. 그렇지 못하면 거부로 다룹니다.
- `ttl`(초) 동안 같은 요청의 결과를 캐시할 수 있습니다. 거부와 추가 인증은 `ttl` 0입니다.
- PDP가 중앙(관리 서버)과 단절되면 모든 응답에 헤더 `Ztop-Central-Link: down`을 붙입니다. 이때 C·S 등급 자원은 `DENY_GRADE_DISCONNECTED`로 거부하고, O 등급은 갖고 있는 번들로 판단합니다. 이 헤더를 받은 PEP는 O 등급으로 확인되지 않은 캐시의 허용을 `ttl`이 남았어도 버립니다.

### 2.4 인증

PEP는 PDP에 상호 인증으로 접속합니다(PEP 인증서 mTLS가 기본). 요청의 PEP 식별은 인증서에서 정하며, PEP가 보낸 주체 속성은 그 PEP에 허락된 속성만 판단에 씁니다.

## 3. 오류 (RFC 9457)

정책 관리 API의 오류 형식입니다. 판단 API의 오류는 2.3절을 따릅니다.

| 코드 | HTTP | 뜻 |
|---|---|---|
| `invalid_request` | 400 | 형식이 잘못된 요청 |
| `unauthenticated` | 401 | 인증 실패 |
| `forbidden` | 403 | 권한 없음 |
| `tenant_mismatch` | 403 | 요청 테넌트와 자격 증명 테넌트가 다름 |
| `not_found` | 404 | 없는 리소스 |
| `version_conflict` | 409 | 판(version)이 맞지 않음 |
| `in_use` | 409 | 다른 리소스가 쓰고 있어 지울 수 없음 |
| `payload_too_large` | 413 | 요청이 너무 큼 |
| `validation_failed` | 422 | 검증 실패 |
| `approval_required` | 202 | 승인이 필요한 변경(접수만 됨) |
| `unknown_sample` | 422 | 알 수 없는 샘플 이름 |
| `rate_limited` | 429 | 요청이 너무 많음 |
| `unsupported_function` | 501 | 지원하지 않는 함수 |
| `unavailable` | 503 | 일시적으로 쓸 수 없음 |
| `internal_error` | 500 | 내부 오류 |
| `cursor_expired` | 410 | 목록 커서 만료 |

문자열이 스키마의 `maxLength`를 넘거나 목록이 `maxItems`를 넘으면 `validation_failed`(422)이고, `errors[].code`는 각각 `max_length`, `max_items`입니다. 길이는 바이트가 아니라 글자(코드 포인트) 수로 셉니다.

정확한 상태 코드와 설명은 `problems/codes.yaml`과 `problems/*.md`가 정본입니다.

## 4. 정책 관리 API (정책 부분)

모든 리소스를 같은 봉투(`apiVersion`·`kind`·`metadata`·`spec`·`status`)로 다루는 선언형 API입니다. 1차년도 공개판은 `Policy`·`PolicySet`·`PolicyModel` 세 종류를 다룹니다.

### 4.1 호출

| 번호 | 호출 | 경로 | 하는 일 |
|---|---|---|---|
| M1 | Get | `GET /mgmt/v1/{kind}/{id}` | 한 건 읽기 |
| M2 | List | `GET /mgmt/v1/{kind}` | 목록(페이지 커서) |
| - | ListVersions | `GET /mgmt/v1/{kind}/{id}/versions` | 판 이력 |
| M3 | Apply | `POST /mgmt/v1:apply` | 여러 리소스를 한 번에 등록·수정(선언형) |
| M4 | Delete | `DELETE /mgmt/v1/{kind}/{id}` | 삭제 |
| M5 | Validate | `POST /mgmt/v1:validate` | 적용하지 않고 문법·충돌·스키마 검사 |
| M6 | Simulate | `POST /mgmt/v1:simulate` | 게시 전에 판단 미리 보기 |
| M7 | Publish | `POST /mgmt/v1:publish` | 정책 세트의 한 판을 PDP에 게시. 이전 판을 게시하면 롤백 |
| - | About | `GET /mgmt/v1/about` | 제품·판 정보 |

### 4.2 인증

OAuth 2.0을 씁니다. 사람(관리자)은 OpenID Connect 로그인, 자동화는 client credentials로 받은 접근 토큰을 `Authorization: Bearer`로 보냅니다.

### 4.3 판과 동시성

- 리소스는 수정할 때마다 `metadata.version`이 하나씩 올라갑니다.
- 수정 요청에 기대하는 `version`을 넣으면, 다른 사람이 먼저 바꾼 경우 `version_conflict`(409)가 돌아옵니다.
- 게시(M7)는 정책 세트 이름과 판을 지정합니다: `{"policy_set": "ps-main", "version": 7, "target": "all"}`.

### 4.4 흐름

```
Apply(M3) → Validate(M5) → Simulate(M6, 선택) → 승인 → Publish(M7) → PDP가 번들로 판단
```

## 5. 예시

`examples/runtime/f1/`(판단 요청·응답), `examples/mgmt/`(적용·검증·시뮬레이션·게시·오류)에 있습니다. 모든 예시는 해당 스키마로 검증됩니다.

## 부록 A. 적합성 시험 항목 (초안)

| ID | 항목 |
|---|---|
| T-API-01 | 판단 요청 필수 필드(`subject`·`resource`·`action`)가 없으면 HTTP 400과 오류 문자열 |
| T-API-02 | 거부 결정은 HTTP 200과 `decision: false`, 이유 코드 1개 이상 |
| T-API-03 | `/.well-known/authzen-configuration` 응답이 스키마를 따름 |
| T-API-04 | 판이 다른 수정은 `version_conflict` |
| T-API-05 | 검증 실패는 `validation_failed`와 문제 목록 |
| T-API-06 | 테넌트가 다른 자격 증명은 `tenant_mismatch` |
