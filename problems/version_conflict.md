# version_conflict

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/version_conflict.md` |
| HTTP | 409 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**버전 충돌** — `metadata.version`이 저장된 값과 다릅니다 (낙관적 잠금). 최신본을 다시 읽고 적용하세요.

명령형 kind(`ResponseAction`)를 다른 `spec`으로 다시 적용할 때도 409를 씁니다 (TTA ② 5.8.4, 안).

## English

**Version conflict** — `metadata.version` differs from the stored value (optimistic locking). Read the latest version and apply again.

409 is also returned when a command kind (`ResponseAction`) is applied again with a different `spec` (TTA-2 5.8.4, draft).

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/version_conflict.md",
  "title": "Version conflict",
  "status": 409,
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
