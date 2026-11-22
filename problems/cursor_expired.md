# cursor_expired

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/cursor_expired.md` |
| HTTP | 410 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**커서 보관 기한 지남**: `GET /context/v1/changes?cursor=`의 커서가 보관 기한(초기 24시간)을 넘었습니다. 그 사이 변경을 이어서 줄 수 없습니다. 필요한 대상을 `POST /context/v1/query`로 다시 읽어 맞춘 뒤, 커서 없이 다시 구독하세요.

## English

**Cursor expired**: the cursor of `GET /context/v1/changes?cursor=` is older than the retention (24 hours at first), so the changes since then cannot be replayed. Read the entities you need again with `POST /context/v1/query`, then subscribe again without a cursor.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/cursor_expired.md",
  "title": "Cursor expired",
  "status": 410,
  "request_id": "7f3c2a10-0000-4000-8000-000000000004"
}
```
