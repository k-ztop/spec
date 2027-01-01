# 기여 안내 / Contributing

K-ZTOP 명세(`k-ztop/spec`)에 관심을 가져 주셔서 고맙습니다.
Thank you for contributing to the K-ZTOP specification.

## 명세를 바꾸고 싶을 때 / Proposing a change

1. 먼저 [이슈](https://github.com/k-ztop/spec/issues)에 무엇이 왜 필요한지 적어 주세요. 쓰려는 장면과 요청·응답 예가 있으면 좋습니다.
2. 방향이 정해지면 저장소를 포크해 Pull request를 보내 주세요. `main`에는 직접 올리지 않습니다.
3. 스키마를 바꾸면 `examples/`의 예시도 함께 고쳐 주세요.

Open an issue first, then send a pull request from a fork. Update the examples together with the schemas.

## PR 규칙 / Pull requests

1. 한 PR에는 한 가지 변경만 넣습니다. / One change per pull request.
2. 모든 커밋에 `Signed-off-by:`를 붙입니다(`git commit -s`, [DCO 1.1](https://developercertificate.org/)). / Sign off every commit.
3. 호환을 깨는 변경은 PR 설명에 적고 이전 방법을 함께 씁니다. / Mark breaking changes and describe the migration.
4. 비밀값·내부 접속 정보·개인정보를 올리지 않습니다. / Never commit secrets or personal data.
5. 메인테이너 1명 이상의 승인 후 병합합니다. 공개판은 개발 저장소에서 만들기 때문에, 받아들인 변경은 다음 공개판에 반영합니다. / Accepted changes appear in the next public edition.

## 보안 취약점 / Security issues

취약점은 공개 이슈로 올리지 말고 [platform 저장소의 보안 정책](https://github.com/k-ztop/platform/blob/main/SECURITY.md)에 적힌 메일로 알려 주세요.
Do not open public issues for vulnerabilities; write to the address in the [security policy of the platform repository](https://github.com/k-ztop/platform/blob/main/SECURITY.md).

## 라이선스 / License

기여한 내용은 [Apache License 2.0](LICENSE)으로 배포됩니다. / Contributions are licensed under the Apache License 2.0.
