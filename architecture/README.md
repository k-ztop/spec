# 아키텍처 한눈에 / Architecture at a glance

참조 아키텍처 본문(TTA ① 초안)은 확정되면 이곳으로 옮깁니다(sga-dev → workspace → spec). 여기에는 명세 파일을 읽기 위한 요약만 둡니다.
The full reference architecture (TTA-1 draft) moves here when confirmed.

```
            F4 Signal (SSF/CAEP)            관리 콘솔·자동화 ── M1~M9 ──▶ 관리 서버 (Java)
 외부 송신자 ──────────────▶ PIP/Signal Hub                                     │ 정책·설정·번들
                               ▲ F2 Attributes                                 ▼
 PEP ── F1 Evaluate (AuthZEN) ──▶ PDP (Go) ── F3 Publish ──▶ 이벤트 (CloudEvents)
  ▲                                                     ▲
  └──── F5 Connect (gRPC 스트림 / REST) ── 관리 서버 (RP-01: Go 런타임 PA 모듈 안) ┘
 플러그인(Provider) ── SPI (gRPC, 별도 프로세스) ── 코어
```

| 구성요소 | 제공 | 부름 |
|---|---|---|
| PDP (ztop-pdp) | F1, `/.well-known/authzen-configuration`, `/.well-known/jwks.json` | F2, F3, 엔진 SPI |
| PIP (ztop-pip) | F2, F4 수신(0.9, D63) | 소스 SPI |
| 이벤트 (ztop-events) | F3 | 감사 내보내기 SPI |
| 관리 서버 (ztop-manager) | M1~M9, F5(현행), `/bundles/v1/…` | — |
| 플랫폼 관리 (ztop-platform) | `/platform/v1/…` | — |
| PEP Agent·장비 | — | F1, F5, F3 |

테넌트는 접속 주소 `https://<tenant>.<server>/`로 정해집니다 (D34).
