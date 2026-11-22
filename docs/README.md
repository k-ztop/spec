# K-ZTOP 1차년도 공개 문서 / First-year public documents

한국형 제로트러스트 오픈 플랫폼(K-ZTOP)의 1차년도(2026) 공개 규격·설계 문서입니다.
명세 파일(OpenAPI·JSON Schema·proto)을 읽는 길잡이이자, 단체표준 제안을 위한 초안의 공개판입니다.

First-year (2026) public specification and design documents of K-ZTOP. They explain the
machine-readable files in this repository and are the public edition of the standard drafts.

| 문서 | 내용 | 기계용 정본 |
|---|---|---|
| [참조 아키텍처](architecture.md) | 구성요소의 역할과 경계, 판단 흐름, 신뢰 경계, 1차년도 공개 범위 | - |
| [공통 API 개요](api-overview.md) | 판단 API(F1, AuthZEN 1.0)와 정책 관리 API(정책 부분)의 호출·요청·응답·오류 규칙 | `api/` |
| [공통 데이터 모델](data-model.md) | 접근 요청·결정·의무, 정책·정책 세트·정책 모델, 코드 목록 | `data-model/` |
| [이벤트·감사 스키마](event-schema.md) | CloudEvents 봉투, 이벤트 유형, 감사 공통 필드, 예시 | `events/` |

- 판: 초안 0.9 (`VERSION`). 실증 단계에서 1.0으로 확정합니다.
- 규칙 수준 표기: **필수**(하여야 한다), **권고**(하는 것이 바람직하다), **선택**(할 수 있다).
- 문서와 기계용 파일이 다르면 기계용 파일이 정본입니다.
- 라이선스: Apache License 2.0 ([LICENSE](../LICENSE)).
