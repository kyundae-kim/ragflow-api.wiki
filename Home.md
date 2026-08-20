# ragflow-api Wiki

`ragflow-api`의 버전 식별 가능한 HTTP 공개 API 문서와 실행 예제다.

## Versioned API documentation

| Version | API reference | Examples | Machine-readable contract |
|---|---|---|---|
| `0.1.0` | [API Reference v0.1.0](API-Reference-v0.1.0) | [Examples v0.1.0](Examples-v0.1.0) | [OpenAPI v0.1.0 JSON](OpenAPI-v0.1.0.json) |

현재 문서 기준 source revision은 [`ca7ea84cefe958e5fdcd2054c26f8bb74b673ab7`](https://github.com/kyundae-kim/ragflow-api/tree/ca7ea84cefe958e5fdcd2054c26f8bb74b673ab7)이며 package/API version은 `0.1.0`이다.

## 문서 사용 순서

1. [API Reference v0.1.0](API-Reference-v0.1.0)에서 endpoint, schema, error, 인증·scope 계약을 확인한다.
2. [Examples v0.1.0](Examples-v0.1.0)에서 `curl` workflow를 실행한다.
3. 배포된 `/openapi.json`의 `info.version`과 Wiki page suffix를 비교한다.
4. exact contract가 필요하면 [OpenAPI v0.1.0 JSON](OpenAPI-v0.1.0.json)의 SHA-256과 source revision을 함께 확인한다.

> 현재 API는 URL `/v1` prefix 대신 `OpenAPI info.version`, package version, release tag, source revision으로 계약을 식별한다. 다음 API version은 기존 version page를 덮어쓰지 않고 새 suffix로 추가한다.
