# approval_required

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/approval_required.md` |
| HTTP | 202 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**결재 대기** — 변경을 적용하려면 결재가 필요해 대기 중입니다. 응답에 `approval_request` ID가 있습니다.

오류가 아니라 안내 상태입니다. M3 `Apply`는 200 + `phase: InReview`, M7 `Publish`는 202로 알립니다 (안).

## English

**Approval required** — The change waits for approval. The response carries the `approval_request` ID.

This is a notice, not an error. M3 `Apply` answers 200 with `phase: InReview`; M7 `Publish` answers 202 (draft).

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/approval_required.md",
  "title": "Approval required",
  "status": 202,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
