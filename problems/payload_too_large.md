# payload_too_large

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/payload_too_large.md` |
| HTTP | 413 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**요청 크기 초과**: 본문이 한도를 넘었습니다. gzip을 푼 크기도 함께 봅니다. 정책 컨텍스트 API(RFC 0001)의 초기 한도는 관측 하나 256 KiB, 묶음 10 MiB(푼 크기 64 MiB)·1,000건, 확장 합계 32 KiB입니다. 한도는 `GET /context/v1/capabilities`의 `limits`에 있습니다. 나눠서 다시 보내세요.

## English

**Payload too large**: the body is over the limit, also counting the size after gzip. The first limits of the policy context API (RFC 0001) are 256 KiB per observation, 10 MiB per batch (64 MiB unpacked) and 1,000 items, 32 KiB of extensions. `GET /context/v1/capabilities` lists them under `limits`. Split the body and send again.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/payload_too_large.md",
  "title": "Payload too large",
  "status": 413,
  "request_id": "7f3c2a10-0000-4000-8000-000000000003"
}
```
