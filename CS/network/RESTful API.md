# RESTful API

RESTful API는 HTTP의 자원(Resource), 행위(Method), 표현(Representation)을 기준으로 API를 설계하는 방식이다.

핵심은 URL에는 행위보다 자원을 표현하고, 그 자원에 어떤 작업을 할지는 HTTP 메서드로 표현하는 것이다.

예를 들어 회원 목록 조회는 `/members/getMembers`보다 `GET /members`처럼 표현한다.

## REST의 기본 관점

RESTful API에서 중요한 기준은 다음과 같다.

- 자원: URI로 식별되는 대상이다. 예: `/members`, `/orders/1`
- 행위: HTTP 메서드로 표현한다. 예: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- 표현: 클라이언트와 서버가 주고받는 데이터 형식이다. 보통 JSON을 사용한다.
- 무상태성: 서버는 각 요청을 독립적으로 처리하고, 이전 요청의 문맥에 의존하지 않는다.

RESTful하다는 것은 단순히 JSON을 쓴다는 뜻이 아니다. URI는 자원을 나타내고, HTTP 메서드와 상태 코드를 의미에 맞게 사용하는 설계에 가깝다.

## HTTP 메서드 종류

| 메서드 | 주 용도 | 멱등성 | 특징 |
| --- | --- | --- | --- |
| `GET` | 자원 조회 | 멱등 | 서버 상태를 변경하지 않는 조회 요청에 사용한다. |
| `POST` | 자원 생성, 명령 실행 | 멱등 아님 | 같은 요청을 여러 번 보내면 여러 자원이 생성되거나 작업이 중복 실행될 수 있다. |
| `PUT` | 자원 전체 교체 | 멱등 | 같은 내용으로 여러 번 요청해도 최종 상태가 같다. |
| `PATCH` | 자원 일부 수정 | 보장되지 않음 | 수정 방식에 따라 멱등일 수도 있고 아닐 수도 있다. |
| `DELETE` | 자원 삭제 | 멱등 | 같은 자원을 여러 번 삭제해도 최종 상태는 삭제된 상태다. |

## 멱등성

멱등성은 같은 요청을 한 번 보내든 여러 번 보내든 서버의 최종 상태가 같다는 의미다.

`GET`은 조회만 하므로 멱등이다. `PUT /members/1`로 같은 회원 정보를 여러 번 덮어쓰면 최종 상태가 같으므로 멱등이다. `DELETE /members/1`도 여러 번 호출해도 최종 상태는 "회원 1이 삭제됨"이므로 멱등이다.

반면 `POST /orders`로 주문을 생성하는 요청은 여러 번 호출하면 주문이 여러 개 생길 수 있다. 그래서 일반적으로 멱등하지 않다.

`PATCH`는 구현에 따라 다르다.

```http
PATCH /products/1

{
  "price": 10000
}
```

위처럼 가격을 10000원으로 바꾸는 요청은 여러 번 보내도 최종 상태가 같다.

```http
PATCH /products/1

{
  "increaseStock": 1
}
```

반대로 재고를 1씩 증가시키는 요청은 여러 번 보내면 결과가 달라진다. 따라서 `PATCH`는 메서드 자체만 보고 항상 멱등이라고 말하면 안 된다.

## 메서드별 특징

## GET

`GET`은 자원을 조회할 때 사용한다.

- 요청 본문(body)을 사용하지 않는 것이 일반적이다.
- 조회 조건은 주로 query parameter로 전달한다.
- 캐싱하기 쉽다.
- 서버 상태를 변경하지 않는 안전한 메서드로 분류된다.

예시:

```http
GET /members?role=admin&page=1
```

## POST

`POST`는 자원을 새로 만들거나, 단순 CRUD로 표현하기 어려운 명령을 실행할 때 사용한다.

- 요청 본문에 생성하거나 처리할 데이터를 담는다.
- 같은 요청을 반복하면 중복 생성이나 중복 실행이 일어날 수 있다.
- 생성 성공 시 `201 Created`를 사용할 수 있다.

예시:

```http
POST /members

{
  "name": "Kim",
  "email": "kim@example.com"
}
```

## PUT

`PUT`은 특정 자원을 요청 본문의 내용으로 전체 교체할 때 사용한다.

- 클라이언트가 대상 자원의 URI를 알고 있을 때 자연스럽다.
- 전체 교체 의미가 강하므로 빠진 필드는 제거되거나 기본값 처리될 수 있다.
- 같은 요청을 반복해도 최종 상태가 같으므로 멱등이다.

예시:

```http
PUT /members/1

{
  "name": "Kim",
  "email": "new-kim@example.com"
}
```

## PATCH

`PATCH`는 특정 자원의 일부만 수정할 때 사용한다.

- 변경할 필드만 전달할 수 있다.
- 부분 수정이라 `PUT`보다 요청 본문이 작을 수 있다.
- 멱등성은 API가 어떤 수정 명령을 정의했는지에 따라 달라진다.

예시:

```http
PATCH /members/1

{
  "email": "new-kim@example.com"
}
```

## DELETE

`DELETE`는 자원을 삭제할 때 사용한다.

- 같은 삭제 요청을 여러 번 보내도 최종 상태는 삭제된 상태다.
- 이미 삭제된 자원에 다시 삭제 요청을 보냈을 때 `404 Not Found`를 줄지, `204 No Content`를 줄지는 API 정책에 따라 다를 수 있다.

예시:

```http
DELETE /members/1
```

## 대표적인 상태 코드

## 2xx 성공

| 상태 코드 | 의미 | 사용 예시 |
| --- | --- | --- |
| `200 OK` | 요청 성공 | 조회 성공, 수정 후 응답 본문 반환 |
| `201 Created` | 자원 생성 성공 | `POST /members`로 회원 생성 |
| `204 No Content` | 성공했지만 응답 본문 없음 | 삭제 성공, 수정 성공 후 본문 없음 |

## 3xx 리다이렉션

| 상태 코드 | 의미 | 사용 예시 |
| --- | --- | --- |
| `301 Moved Permanently` | 자원이 영구적으로 이동됨 | URL이 영구 변경됨 |
| `302 Found` | 임시 리다이렉션 | 로그인 후 임시 이동 |
| `304 Not Modified` | 캐시된 자원을 그대로 사용 가능 | 조건부 GET에서 변경 없음 |

## 4xx 클라이언트 오류

| 상태 코드 | 의미 | 사용 예시 |
| --- | --- | --- |
| `400 Bad Request` | 요청 형식이나 값이 잘못됨 | 필수 파라미터 누락, JSON 형식 오류 |
| `401 Unauthorized` | 인증이 필요하거나 실패함 | 로그인하지 않은 요청 |
| `403 Forbidden` | 인증은 됐지만 권한이 없음 | 일반 사용자가 관리자 API 호출 |
| `404 Not Found` | 요청한 자원이 없음 | 존재하지 않는 회원 조회 |
| `409 Conflict` | 현재 자원 상태와 요청이 충돌함 | 중복 이메일, 버전 충돌 |
| `422 Unprocessable Content` | 문법은 맞지만 비즈니스 규칙상 처리 불가 | 주문 수량이 재고보다 많음 |

## 5xx 서버 오류

| 상태 코드 | 의미 | 사용 예시 |
| --- | --- | --- |
| `500 Internal Server Error` | 서버 내부 오류 | 예상하지 못한 예외 |
| `502 Bad Gateway` | 게이트웨이가 상위 서버에서 잘못된 응답을 받음 | 프록시 뒤의 서버 오류 |
| `503 Service Unavailable` | 서버가 일시적으로 요청을 처리할 수 없음 | 점검, 과부하 |
| `504 Gateway Timeout` | 게이트웨이가 상위 서버 응답을 시간 안에 받지 못함 | 외부 API 지연 |

## 파라미터 전달 방법

## Path Parameter

Path parameter는 URI 경로 안에 자원 식별자를 넣는 방식이다.

```http
GET /members/1
GET /orders/10/items/3
```

특징은 다음과 같다.

- 특정 자원을 식별할 때 사용한다.
- 계층 구조를 표현하기 좋다.
- 필수 값에 가깝다. 없으면 어떤 자원을 대상으로 하는지 알 수 없다.

`/members/1`에서 `1`은 회원 목록을 필터링하는 조건이 아니라, 특정 회원 자원을 식별하는 값이다.

## Query Parameter

Query parameter는 URI 뒤에 `?key=value` 형태로 조건을 붙이는 방식이다.

```http
GET /members?role=admin&page=1&size=20
```

특징은 다음과 같다.

- 조회 조건, 필터, 정렬, 페이징에 적합하다.
- 선택적인 조건을 표현하기 좋다.
- URL에 드러나므로 민감한 값을 담으면 안 된다.
- 브라우저나 프록시 캐시와 함께 쓰기 쉽다.

즉, "어떤 자원인가"는 path parameter로, "어떻게 조회할 것인가"는 query parameter로 표현하는 편이 자연스럽다.

## Request Body

Request body는 HTTP 요청 본문에 데이터를 담는 방식이다.

```http
POST /members
Content-Type: application/json

{
  "name": "Kim",
  "email": "kim@example.com"
}
```

특징은 다음과 같다.

- 생성, 수정처럼 전달할 데이터가 많을 때 사용한다.
- JSON처럼 구조화된 데이터를 담기 좋다.
- URL에 노출되지 않는다.
- 일반적으로 `POST`, `PUT`, `PATCH`에서 사용한다.

`GET` 요청에도 기술적으로 body를 넣을 수 있는 환경이 있지만, 의미가 명확하지 않고 중간 프록시나 서버 프레임워크가 일관되게 처리하지 않을 수 있다. 조회 조건은 query parameter로 보내는 것이 일반적이다.

## 예시 설계

회원 API를 RESTful하게 설계하면 다음처럼 나눌 수 있다.

| 기능 | HTTP 요청 | 설명 |
| --- | --- | --- |
| 회원 목록 조회 | `GET /members?page=1&size=20` | 목록 조회 조건은 query parameter |
| 회원 단건 조회 | `GET /members/1` | 특정 회원 식별자는 path parameter |
| 회원 생성 | `POST /members` | 생성할 회원 정보는 body |
| 회원 전체 수정 | `PUT /members/1` | 회원 1번 자원을 body 내용으로 전체 교체 |
| 회원 일부 수정 | `PATCH /members/1` | 변경할 필드만 body |
| 회원 삭제 | `DELETE /members/1` | 회원 1번 자원 삭제 |

## 관련 개념

- [[Network]]
- [[Spring]]
- [[Dispatcher Servlet]]
- [[Annotation]]

