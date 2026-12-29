# K-ZTOP 이벤트·감사 스키마 (초안 0.9)

플랫폼 구성요소가 남기는 결정·집행·위반·인증·신호·변경·동기화 기록의 공통 형식을 정합니다.
기계용 정본은 `events/*.v1.schema.json`이고, 예시는 `examples/events/`에 있습니다.

## 1. 원칙

- 모든 이벤트는 **CloudEvents 1.0 구조화 JSON**으로 담습니다.
- 봉투(공통 속성)와 `data`(유형별 내용)를 나눕니다. `data`의 모양은 `dataschema`가 가리키는 스키마로 검증합니다.
- 모든 이벤트에 테넌트(`tenantid`)와 순번(`sequence`)이 있습니다.
- 개인정보 속성은 저장·전달 전에 가립니다(`hmac-sha256:<kid>:<base64url>`).
- 받는 쪽은 모르는 필드를 무시합니다(전방 호환).

## 2. 봉투

| 속성 | 필수 | 내용 |
|---|---|---|
| `specversion` | 예 | `1.0` |
| `id` | 예 | 이벤트 ID |
| `source` | 예 | 이벤트를 낸 인스턴스 |
| `type` | 예 | `kr.ztop.<유형>.v1` |
| `time` | 예 | 발생 시각(RFC 3339) |
| `dataschema` | 예 | `https://github.com/k-ztop/spec/blob/main/events/<유형>.v1.schema.json` |
| `tenantid` | 예 | 테넌트 |
| `sequence` | 예 | 20자리 0 채움 문자열. `source`마다 1부터 |
| `data` | 예 | 유형별 내용 |
| `subject`, `datacontenttype` | 아니오 | CloudEvents 표준 속성 |
| `requestid`, `sessionid`, `decisionid`, `policyrev`, `pepid`, `traceparent` | 유형에 따라 | K-ZTOP 확장. 예: 결정 이벤트는 `decisionid`·`policyrev` 필수 |

### 2.1 유형별 필수 확장

| 유형 | 반드시 있는 확장 | 예외 |
|---|---|---|
| `decision` | `decisionid`, `policyrev` | - |
| `enforcement` | `pepid`, `decisionid` | `data.command`가 있으면 `decisionid`는 없어도 됨 |
| `violation` | `decisionid` | `data.rule`이 `M-`로 시작하면 `decisionid`는 없어도 됨 |
| `sync` | `pepid` | - |
| `authn` | 없음 | - |
| `signal` | 없음 | - |
| `change` | 없음 | - |
| `context` | 없음 | - |

유형별 필수 확장과 `type`·`dataschema` 짝은 `events/rules.v1.schema.json`이 검사합니다.

## 3. 공통 `data` 필드

| 필드 | 필수 | 내용 |
|---|---|---|
| `tenant_id` | 예 | 테넌트 |
| `actor` | 예 | 행위자(사용자·서비스·PEP) |
| `action` | 예 | 한 일 |
| `outcome` | 예 | `success`, `failure`, `allow`, `deny` |
| `severity` | 예 | `info`, `low`, `medium`, `high`, `critical` |
| `target` | 아니오 | 대상 |
| `reason_codes` | 아니오 | 이유 코드([데이터 모델](data-model.md) 3.2) |
| `n2sf_grade` | 아니오 | 자원 등급 |

각 유형 스키마는 이 필드를 펼쳐 담아, 생성 코드의 타입이 한 층으로 유지됩니다.

## 4. 이벤트 유형

| `type` | 언제 | OCSF 1.9 대응 |
|---|---|---|
| `kr.ztop.decision.v1` | PDP가 판단했을 때 | Authorize Session (3003) |
| `kr.ztop.enforcement.v1` | PEP가 결정을 집행했을 때 | Web Resource Access Activity (6004) |
| `kr.ztop.violation.v1` | 정책 위반, 차단, 우회 시도 | Detection Finding (2004) |
| `kr.ztop.authn.v1` | 로그인, 추가 인증, 토큰 상태 | Authentication (3002) |
| `kr.ztop.signal.v1` | 외부 신호 수신, 위험 변화 | Detection Finding (2004) |
| `kr.ztop.change.v1` | 정책·설정 변경, 승인, 관리자 감사 | Entity Management (3004) |
| `kr.ztop.sync.v1` | PEP 등록, 상태, 번들 동기화, 연결 끊김 | Device Config State Change (5019) |
| `kr.ztop.context.v1` | 판단에 쓰는 속성의 변경 확정 | - |

OCSF 대응은 각 스키마의 `description`에 적었고, 필드 단위 대응은 1.0에서 정합니다.

## 5. 예시: 결정 이벤트

```json
{
  "specversion": "1.0",
  "id": "0193b2c4-...",
  "source": "/ztop/default/pdp/pdp-0",
  "type": "kr.ztop.decision.v1",
  "time": "2026-11-22T09:00:00Z",
  "dataschema": "https://github.com/k-ztop/spec/blob/main/events/decision.v1.schema.json",
  "tenantid": "default",
  "sequence": "00000000000000000042",
  "decisionid": "0193b2c4-...",
  "policyrev": "default:ps-main@7",
  "data": {
    "tenant_id": "default",
    "actor": {"type": "user", "id": "alice"},
    "target": {"type": "web_page", "id": "/doc"},
    "action": "read",
    "outcome": "allow",
    "severity": "info",
    "reason_codes": ["ALLOW_POLICY"],
    "n2sf_grade": "O"
  }
}
```

실제 필드는 `examples/events/decision.json` 등 유형별 예시를 보세요.

## 6. 감사

- 감사 기록은 위 이벤트 형식 그대로 남깁니다. 결정 이벤트의 `policyrev`로 그때 쓴 정책 판을 찾아 판단 근거를 조회합니다.
- 같은 판단이 짧은 시간에 반복되면 묶어서 기록할 수 있습니다(허용 결정의 집계).
- 보존 기간과 외부 전달(SIEM 등)은 설치마다 정합니다.

## 부록 A. 적합성 시험 항목 (초안)

| ID | 항목 |
|---|---|
| T-EV-01 | 봉투 필수 속성이 모두 있음 |
| T-EV-02 | `type`과 `dataschema`가 짝을 이룸 |
| T-EV-03 | 이벤트에 2.1절의 유형별 필수 확장이 모두 있음(예외 포함) |
| T-EV-04 | `sequence`가 `source`마다 늘어남 |
| T-EV-05 | 모든 예시가 스키마를 통과 |
