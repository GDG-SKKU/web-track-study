---
title: "1주차: Network & HTTP"
weight: 2
---

# 1주차: Network & HTTP

백엔드의 핵심 역할은 클라이언트의 요청을 받아 적절한 응답을 보내주는 것입니다. 이 요청과 응답은 정해진 규칙(프로토콜)을 따르며, 이번 주에는 그 규칙들을 학습합니다.

코드를 작성하는 것도 중요하지만, 이런 기본 개념을 먼저 이해해야 더 효율적으로 개발할 수 있습니다.

{{% details title="아래 자료는 참고용입니다" %}}
모든 자료는 참고 자료일 뿐이고, 자유롭게 검색해서 공부하셔도 됩니다!
이미 알고 있는 내용이라면 복습 겸 정리하거나, 평소 궁금했던 부분을 찾아 다른 분들에게 소개하는 느낌으로 정리해주셔도 좋습니다.
{{% /details %}}

## 공부할 내용

### 1. HTTP

HTTP는 인터넷에서 정보를 주고받기 위한 텍스트 기반 통신 규약(프로토콜)입니다.

#### HTTP 개요

HTTP가 어떤 흐름으로 통신이 오고가는지, 어떤 메세지 구조를 가지는지 살펴봅니다.

- [MDN — HTTP 개요](https://developer.mozilla.org/ko/docs/Web/HTTP/Overview)

#### HTTP 헤더

요청 및 응답에 부가적인 정보(콘텐츠 타입, 인증 정보, 출처 등)를 담는 부분입니다. 양이 많으니 "이런 것들이 있구나" 정도로 훑어보세요.

- [MDN — HTTP 헤더](https://developer.mozilla.org/ko/docs/Web/HTTP/Headers)

#### HTTP 요청 메서드

리소스에 대해 수행할 행동을 나타냅니다. GET, POST, PUT, DELETE 외에도 HEAD, OPTIONS 등 다양한 메서드가 있습니다.

- [MDN — HTTP 요청 메서드](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods)

#### HTTP 상태 코드

요청이 성공했는지, 실패했는지를 알려주는 숫자 코드입니다. 상태 코드를 잘 활용하면 에러 내용을 구구절절 적지 않아도 코드만으로 상황을 파악할 수 있습니다.

- [MDN — HTTP 상태 코드](https://developer.mozilla.org/ko/docs/Web/HTTP/Status)

### 2. DNS, Domain Name, Hosting

`https://google.com`을 주소창에 입력하면 어떻게 해당 서버에 접속할 수 있을까요?

#### DNS (Domain Name System)

사람이 읽을 수 있는 도메인 이름을 IP 주소로 변환해주는 시스템입니다. 도메인 → IP 변환의 라우팅 흐름을 살펴보세요.

- [AWS — DNS란 무엇인가요?](https://aws.amazon.com/ko/route53/what-is-dns/)

#### Domain Name 관련 용어

도메인 이름, 하위 도메인, 네이키드 도메인 등의 용어를 정리합니다.

- [Google — 도메인 이름 용어 목록](https://support.google.com/a/answer/2573637?hl=ko)

#### Web Hosting

서버 컴퓨터의 전체 또는 일정 공간을 임대하여 웹 서비스를 운영하는 것을 말합니다.

- [AWS — 웹 호스팅이란 무엇인가요?](https://aws.amazon.com/ko/what-is/web-hosting/)

### 3. REST API

백엔드의 핵심 업무 중 하나는 API를 설계하고 개발하는 것입니다.

**API**(Application Programming Interface)는 소프트웨어 시스템 간 통신 규칙을 정의한 것이고, **REST**(Representational State Transfer)는 API의 작동 방식에 대한 조건을 정의하는 소프트웨어 아키텍처입니다.

REST의 설계 규칙을 잘 따르는 API를 **RESTful**하다고 합니다. 설계 규칙을 자세히 살펴보세요!

- [NHN Cloud — REST API 제대로 알기](https://meetup.nhncloud.com/posts/92)

### 웹사이트는 이렇게 동작합니다

1. 유저가 웹브라우저에 URL을 입력
2. 웹브라우저가 DNS 서버에 도메인 이름 해석(resolve) 요청
3. DNS 서버가 알려준 IP 주소로 HTTP 요청 전송
4. 요청을 받은 프론트엔드 서버가 백엔드 서버에 API 요청을 보내 필요한 정보 획득
5. 획득한 정보로 HTML 페이지를 렌더링하여 유저에게 전송

## 실습 과제

이번 주는 코드 작성 없이 이론에 집중합니다.

### 과제 1: 학습 정리

위의 내용을 공부한 뒤, 아래 항목들을 자신만의 언어로 정리해주세요.

- HTTP 메서드 종류와 각각의 용도
- 자주 사용되는 HTTP 상태 코드 (최소 10개)와 의미
- DNS 동작 흐름
- REST API 설계 규칙

### 과제 2: API 설계 연습

영화 리뷰 서비스의 API를 직접 설계해보세요. 아래 기능에 대해 **HTTP 메서드, URL 경로, 요청/응답 형식**을 정의해주세요.

- 영화 목록 조회
- 특정 영화 조회
- 영화 등록
- 영화 정보 수정
- 영화 삭제
- 특정 영화에 리뷰 작성
- 특정 영화의 리뷰 목록 조회

REST API 설계 규칙을 최대한 지켜서 작성해보세요!

{{% details title="예시" %}}

```
GET /movies          → 영화 목록 조회
GET /movies/:id      → 특정 영화 조회
POST /movies         → 영화 등록
...
```

요청/응답 형식도 JSON으로 작성해보세요.

{{% /details %}}
