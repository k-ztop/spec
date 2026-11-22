# unavailable

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/unavailable.md` |
| HTTP | 503 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**일시 사용 불가** — 일시적으로 사용할 수 없습니다. PDP 통신 단절 시의 집행은 PEP의 통신 단절 시 집행 정책(`failsafe`)을 따릅니다.

## English

**Unavailable** — Temporarily unavailable. While the PDP is unreachable, enforcement follows the PEP failsafe policy.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/unavailable.md",
  "title": "Unavailable",
  "status": 503,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
