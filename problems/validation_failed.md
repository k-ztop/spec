# validation_failed

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/validation_failed.md` |
| HTTP | 422 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**검증 실패** — 정책 문법·스키마·충돌 검사에 실패했거나, 서버 전용 필드(예: `ApprovalRequest`의 `state`)를 쓰려고 했습니다.

M3 `Apply` 거부에 씁니다. M5 `Validate`는 검사 결과를 200으로 돌려줍니다.

## English

**Validation failed** — Policy syntax, schema or conflict checks failed, or the request tried to write server-only fields (e.g. `state` of `ApprovalRequest`).

Used when M3 `Apply` is refused. M5 `Validate` returns its findings with 200.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/validation_failed.md",
  "title": "Validation failed",
  "status": 422,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
