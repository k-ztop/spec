# K-ZTOP spec (공개판)

K-ZTOP 제로트러스트 오픈 플랫폼의 표준 명세 1차년도(2026) 공개판입니다.
PDP·PEP·정책 관리 사이의 표준 API와 공통 이벤트·감사 스키마 초안(v0.9)을 담습니다.

First-year public edition of the K-ZTOP specification: the decision API, the policy part of
the management API, and the common event and audit schemas (draft v0.9).

## 들어 있는 것

| 경로 | 내용 |
|---|---|
| `api/runtime/access.openapi.yaml`, `api/runtime/proto/ztop/access` | 판단 API (F1). AuthZEN 1.0 REST와 gRPC |
| `api/mgmt/mgmt.openapi.yaml` | 정책 관리 API: 정책·정책 세트·정책 모델의 조회·등록·삭제·검증·시뮬레이션·게시 |
| `events/` | 공통 이벤트·감사 스키마 (CloudEvents 봉투, 결정·집행·위반·인증·변경 등) |
| `data-model/` | 위 API와 이벤트가 쓰는 데이터 모델 (JSON Schema 2020-12) |
| `problems/` | 오류 코드 (RFC 9457 problem+json) |
| `examples/` | 요청·응답·이벤트 예시 |
| `gen/go/ztop/access` | 판단 gRPC의 Go 생성 코드 |

## 문서 / Documents

| 문서 | 내용 |
|---|---|
| [참조 아키텍처](docs/architecture.md) | 구성요소의 역할과 경계, 판단 흐름, 신뢰 경계, 1차년도 공개 범위 |
| [공통 API 개요](docs/api-overview.md) | 판단 API(F1)와 정책 관리 API의 호출·요청·응답·오류 규칙 |
| [공통 데이터 모델](docs/data-model.md) | 접근 요청·결정·의무, 정책·정책 세트·정책 모델, 코드 목록 |
| [이벤트·감사 스키마](docs/event-schema.md) | CloudEvents 봉투, 이벤트 유형, 감사 공통 필드 |

참조 구현은 [k-ztop/platform](https://github.com/k-ztop/platform)에 있습니다.

## 참여하기

- 오류·제안: [Issues](https://github.com/k-ztop/spec/issues)
- 명세 수정: [CONTRIBUTING.md](CONTRIBUTING.md)
- 변경 내용: [CHANGELOG.md](CHANGELOG.md)

## 버전

`VERSION` 파일의 판을 따릅니다. 1차년도 공개판은 초안(0.9) 단계로, 실증 단계에서 1.0으로 확정합니다.

## 라이선스

Apache License 2.0. [LICENSE](LICENSE)를 보세요.
