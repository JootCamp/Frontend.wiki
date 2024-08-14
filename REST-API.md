# REST API 정리

## REST란?

REST는 Representational State Transfer의 약자로, 이름으로 구분하여 해당 자원의 상태를 주고받는 모든 것을 의미합니다.

1. **HTTP URI(Uniform Resource Identifier)**를 통해 자원(Resource)을 명시하고,
2. **HTTP Method(POST, GET, PUT, DELETE, PATCH)**를 통해,
3. 해당 자원(URI)에 대한 CRUD Operation을 적용하는 것을 의미합니다.

### CRUD Operation

- **Create** - `POST`
- **Read** - `GET`
- **Update** - `PUT`, `PATCH`
- **Delete** - `DELETE`

## REST의 구성 요소

1. **자원(Resource)**: HTTP URI
2. **자원에 대한 행위(Verb)**: HTTP Method
3. **자원에 대한 행위의 내용(Representations)**: HTTP Message Payload

## REST의 특징

1. **Server-Client 구조**: 서버-클라이언트 구조
2. **Stateless**: 무상태
3. **Cacheable**: 캐시 처리 가능
4. **Layered System**: 계층화
5. **Uniform Interface**: 인터페이스 일관성

## REST의 장점

- HTTP 프로토콜의 인프라 그대로 사용 (별도의 인프라 구축 필요 없음)
- HTTP 표준 프로토콜을 따르는 모든 플랫폼에서 사용 가능
- Hypermedia API의 기본을 충실히 따르면서 범용성 보장
- 서버와 클라이언트의 역할을 명확히 분리
- REST API 메시지의 의도하는 바를 쉽게 파악 가능

## REST의 단점

- 표준 자체가 존재하지 않아 정의가 필요
- HTTP Method 형태가 제한적임
- 구형 브라우저와 호환되지 않음 (특히 Internet Explorer)

## REST API란?

REST의 원리를 따르는 API를 의미합니다.

## REST API 설계 예시

1. **URI는 동사보다는 명사**를 사용하고, 대문자보다는 소문자를 사용합니다.
2. **마지막에 슬래시(`/`)를 포함하지 않습니다.**
3. **언더바(`_`) 대신 하이픈(`-`)을 사용**합니다.
4. **파일 확장자는 URI에 포함하지 않습니다.**
5. **행위를 URI에 포함하지 않습니다.**
