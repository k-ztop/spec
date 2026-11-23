# 오류 유형 / Problem types

K-ZTOP이 정의한 REST API(F2·F3·F5·M1~M9·플랫폼)는 오류를 **RFC 9457 Problem Details**(`application/problem+json`)로 돌려줍니다.
Errors of the K-ZTOP-defined REST APIs are RFC 9457 Problem Details.

- `type` = `https://github.com/k-ztop/spec/blob/main/problems/<code>.md` (→). 누르면 이 저장소의 설명 문서가 열립니다. / Opening the URL shows the description in this repository.
- F1 `Evaluate`(AuthZEN 구간)는 AuthZEN 1.0 오류 규칙을 따릅니다: 거부는 200 + `decision: false`, 오류는 400·401·403·500과 오류 문자열. / F1 follows AuthZEN error handling.
- 목록(기계용): [codes.yaml](codes.yaml). 스키마: [../api/common/schemas/problem.v1.schema.json](../api/common/schemas/problem.v1.schema.json).

| code | HTTP | 한국어 | English |
|---|---|---|---|
| [`invalid_request`](invalid_request.md) | 400 | 요청 형식 오류 | Invalid request |
| [`validation_failed`](validation_failed.md) | 422 | 검증 실패 | Validation failed |
| [`unauthenticated`](unauthenticated.md) | 401 | 인증 필요 | Unauthenticated |
| [`forbidden`](forbidden.md) | 403 | 권한 없음 | Forbidden |
| [`unknown_sample`](unknown_sample.md) | 422 | 등록되지 않은 샘플 | Unknown sample |
| [`tenant_mismatch`](tenant_mismatch.md) | 403 | 테넌트 불일치 | Tenant mismatch |
| [`not_found`](not_found.md) | 404 | 대상 없음 | Not found |
| [`version_conflict`](version_conflict.md) | 409 | 버전 충돌 | Version conflict |
| [`in_use`](in_use.md) | 409 | 다른 리소스가 쓰고 있음 | In use |
| [`approval_required`](approval_required.md) | 202 | 결재 대기 | Approval required |
| [`rate_limited`](rate_limited.md) | 429 | 요청 한도 초과 | Rate limited |
| [`unsupported_function`](unsupported_function.md) | 501 | 지원하지 않는 함수 | Unsupported function |
| [`unavailable`](unavailable.md) | 503 | 일시 사용 불가 | Unavailable |
| [`internal_error`](internal_error.md) | 500 | 내부 오류 | Internal error |
| [`payload_too_large`](payload_too_large.md) | 413 | 요청 크기 초과 | Payload too large |
| [`cursor_expired`](cursor_expired.md) | 410 | 커서 보관 기한 지남 | Cursor expired |
