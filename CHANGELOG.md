# 변경 기록 / Changelog

공개판의 변경만 적습니다. 1.0 전에는 초안(0.9)이 바뀔 수 있습니다.
Changes of the public edition only. Before 1.0 the draft may change.

## 0.9.0-rc.2 (2027-01-02)

태그와 GitHub Release로 내는 첫 공개판입니다. 0.9.0-rc.1은 공개판에서 태그로 내지 않았습니다.
First public edition with a tag and a GitHub Release (0.9.0-rc.1 was never tagged here).

### 호환 영향 / Compatibility

- 사유 코드 `DENY_GRADE_DISCONNECTED`가 늘었습니다. 중앙과 단절된 PDP가 N2SF C·S 등급 자원을 거부할 때 씁니다. 사유 코드를 정해진 목록으로만 처리하는 PEP는 모르는 코드도 거부로 처리해 주세요.
- 판단 응답에 `Ztop-Central-Link: down` 헤더가 올 수 있습니다. 이 헤더를 본 PEP는 캐시에 남은 허용 중 O 등급으로 확인되지 않은 것을 버립니다.
- `change` 이벤트의 `operation`에 `execute`가 늘었습니다. 값은 앞으로도 늘 수 있습니다.

New values: reason code `DENY_GRADE_DISCONNECTED`, response header `Ztop-Central-Link`, change event
operation `execute`. Treat an unknown reason code as a plain deny. Nothing was removed.

### 추가 / Added

- 판단 API: 대리 호출 헤더 `X-Ztop-On-Behalf-Of-Cert`(허용된 구성요소만 사용)
- 속성 카탈로그: `device.registration`

### 바뀜 / Changed

- 카탈로그와 오류 코드의 비어 있거나 괄호가 잘린 `source` 값을 바로잡아 스키마 검사를 통과합니다.
- 이벤트 예시의 `source`와 구성요소 이름을 공개 이름(`idp`, `pip`)으로 맞췄습니다.
- 정책 관리 API의 자동화 인증 범위(`<Kind>:<verb>`) 설명을 보탰습니다.

### 문서 / Documentation

- API 개요의 오류 설명, 이벤트 유형별 필수 확장 표, 데이터 모델 목록 보완 (외부 기여)
