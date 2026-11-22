# tenant_mismatch

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/tenant_mismatch.md` |
| HTTP | 403 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**테넌트 불일치** — 접속 주소로 정해진 테넌트와 요청 본문의 `tenant_id`가 다릅니다 (D34).

## English

**Tenant mismatch** — The `tenant_id` in the body differs from the tenant of the request host (D34).

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/tenant_mismatch.md",
  "title": "Tenant mismatch",
  "status": 403,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
