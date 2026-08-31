# ragflow-api Wiki

`ragflow-api`의 버전 식별 가능한 HTTP 공개 API 문서와 실행 예제다.

## Versioned API documentation

| Package/source snapshot | HTTP `info.version` | API reference | Examples | Machine-readable contract |
|---|---|---|---|---|
| `v0.2.0` | `0.1.0` | [API Reference v0.2.0](API-Reference-v0.2.0) | [Examples v0.2.0](Examples-v0.2.0) | [OpenAPI v0.2.0 JSON](OpenAPI-v0.2.0.json) |
| `v0.1.0` | `0.1.0` | [API Reference v0.1.0](API-Reference-v0.1.0) | [Examples v0.1.0](Examples-v0.1.0) | [OpenAPI v0.1.0 JSON](OpenAPI-v0.1.0.json) |

현재 `v0.2.0` 문서의 source revision은 [`d6bebafa4f83347284baa3d3c2c066ba0ce07ffa`](https://github.com/kyundae-kim/ragflow-api/tree/d6bebafa4f83347284baa3d3c2c066ba0ce07ffa)다. package version은 `0.2.0`이고, 현재 HTTP `OpenAPI info.version`은 `0.1.0`이다. release tag는 아직 없으며 source snapshot은 `v0.1.0-6-gd6bebaf`로 식별된다.

현재 snapshot은 OpenAPI 10개 path/11개 application operation과 FastAPI discovery 4개 path를 문서화한다. 버전 식별 값이 달라지는 경우 기존 page를 덮어쓰지 않고 새 suffix를 추가한다.

## 문서 사용 순서

1. [API Reference v0.2.0](API-Reference-v0.2.0)에서 endpoint, schema, error, 인증·scope 계약과 traceability matrix를 확인한다.
2. [Examples v0.2.0](Examples-v0.2.0)에서 `curl` workflow를 실행한다.
3. EX-00에서 배포된 `/openapi.json`의 `info.version`과 path/operation set을 확인한다.
4. exact contract가 필요하면 [OpenAPI v0.2.0 JSON](OpenAPI-v0.2.0.json)의 SHA-256과 source revision을 함께 확인한다.

> 현재 API는 URL `/v1` prefix 대신 page/artifact suffix, package version, HTTP `info.version`, source revision, artifact checksum으로 계약을 식별한다. `v0.2.0` suffix는 package/source snapshot이고 HTTP wire version `0.1.0`과는 별개다.
