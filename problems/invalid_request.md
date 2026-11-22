# invalid_request

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/invalid_request.md` |
| HTTP | 400 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**요청 형식 오류** — 요청 본문·매개변수의 형식이나 스키마가 맞지 않습니다.

`errors[]`에 잘못된 필드(JSON Pointer)를 적습니다 (안).

## English

**Invalid request** — The request body or parameters are malformed or do not match the schema.

`errors[]` lists the offending fields as JSON Pointers (draft).

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/invalid_request.md",
  "title": "Invalid request",
  "status": 400,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
