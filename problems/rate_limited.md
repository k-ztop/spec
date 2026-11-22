# rate_limited

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/rate_limited.md` |
| HTTP | 429 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**요청 한도 초과** — 요청 속도 한도를 넘었습니다. `Retry-After` 뒤에 다시 시도하세요.

## English

**Rate limited** — Rate limit exceeded. Retry after `Retry-After`.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/rate_limited.md",
  "title": "Rate limited",
  "status": 429,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
