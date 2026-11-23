# in_use

| | |
|---|---|
| type | `https://github.com/k-ztop/spec/blob/main/problems/in_use.md` |
| HTTP | 409 |
| 상태 / Status | 초안 / draft |

## 한국어

**다른 리소스가 쓰고 있음** - 다른 리소스가 이 리소스를 가리키고 있어 지울 수 없습니다(M4 Delete). 예: 정책 세트의 `policies`에 있는 정책, 사이트가 쓰는 정책 모델, 게시된 정책 세트. 가리키는 쪽을 먼저 바꾸고(정책 세트에서 빼고 게시, 사이트를 다른 모델로) 다시 지우세요. `errors[].path`가 가리키는 쪽입니다(예: `/policy-sets/ztop-base`).

판 번호가 달라 생기는 충돌은 `version_conflict`입니다. 프로그램은 두 코드로 "다시 읽고 판 번호 넣기"와 "가리키는 쪽 먼저 바꾸기"를 나눕니다.

## English

**In use** - another resource refers to this one, so it cannot be deleted (M4 Delete): a policy listed in a policy set, a policy model a site uses, a published policy set. Change the referrer first (take the policy out of the set and publish, point the site at another model) and delete again. `errors[].path` names the referrer (e.g. `/policy-sets/ztop-base`).

A stale version is `version_conflict`; the two codes tell "read again and send the version" from "change the referrer first".

## Example

```json
{
  "type": "https://github.com/k-ztop/spec/blob/main/problems/in_use.md",
  "title": "In use",
  "status": 409,
  "detail": "The policy is used by a policy set; remove it from the set first.",
  "errors": [{"path": "/policy-sets/ztop-base", "code": "in_use", "message": "The policy is used by a policy set; remove it from the set first."}],
  "request_id": "7f3c2a10-0000-4000-8000-000000000001"
}
```
