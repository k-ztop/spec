# 아키텍처 한눈에 / Architecture at a glance

참조 아키텍처 본문은 [docs/architecture.md](../docs/architecture.md)에 있습니다. 여기에는 명세 파일을 읽기 위한 요약만 둡니다.
The full reference architecture is in [docs/architecture.md](../docs/architecture.md).

```
 PEP ── F1 Evaluate (AuthZEN 1.0) ──▶ PDP ◀── 정책 번들 ── 관리 영역 ◀── 정책 관리 API (M1~M7)
  │                                   │
  └──────── 집행 결과 ─────────────────┴──▶ 이벤트·감사 (CloudEvents 1.0)
```

| 구성요소 | 제공 | 명세 |
|---|---|---|
| PDP | F1, `/.well-known/authzen-configuration`, `/.well-known/jwks.json` | `api/runtime/` |
| 관리 영역 | 정책 관리 API M1~M7 | `api/mgmt/` |
| 모든 구성요소 | 이벤트 발행 | `events/` |

테넌트는 접속 주소 `https://<tenant>.<server>/`로 정해집니다.
