# forbidden

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/forbidden.md` |
| HTTP | 403 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**권한 없음** — 인증은 됐지만 이 동작 권한이 없습니다. 권한은 kind × 동사, 결재 관련 kind는 필드·상태 전이 단위로 검사합니다.

## English

**Forbidden** — Authenticated but not allowed. Permissions are checked per kind x verb, and per field and state change for approval kinds.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/forbidden.md",
  "title": "Forbidden",
  "status": 403,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
