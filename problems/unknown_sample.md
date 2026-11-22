# unknown_sample

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/unknown_sample.md` |
| HTTP | 422 |
| 상태 / Status | 초안 (안) / draft |

## 한국어

**등록되지 않은 샘플** - `Sample.spec.sample`이 설치기가 신뢰하는 출처에서 읽은 샘플 매니페스트(`sample_manifest.v1`)의 이름이 아닙니다. 샘플 이름은 고정 목록이 아니라 매니페스트로 등록합니다(SP-E). `GET /platform/v1/sample-manifests`로 켤 수 있는 샘플을 봅니다.

## English

**Unknown sample** - `Sample.spec.sample` is not the name of a sample manifest (`sample_manifest.v1`) the installer read from a trusted source. Sample names are registered by manifest, not a fixed list (SP-E). `GET /platform/v1/sample-manifests` lists what can be switched on.

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/unknown_sample.md",
  "title": "Unknown sample",
  "status": 422,
  "detail": "No sample manifest named web-proxy-x.",
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
