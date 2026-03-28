---
title: "2주차: Node.js & JavaScript"
weight: 3
---

# 2주차: Node.js & JavaScript

JavaScript는 웹 브라우저에서 동작하는 언어로 시작했지만, Node.js를 통해 서버에서도 실행할 수 있게 되었습니다. Node.js는 서버에서 JavaScript를 읽고 실행할 수 있게 해주는 **런타임**입니다.

이번 주에는 JavaScript 문법을 학습하고, Node.js로 간단한 서버를 만들어봅니다.

## 공부할 내용

### 1. JavaScript & Node.js란?

JavaScript의 탄생 배경과 Node.js가 등장하게 된 이유를 알아봅니다.

- [드림코딩 — 자바스크립트 배우기 전 꼭 봐야할 영상 (약 16분)](https://youtu.be/wcsVjmHrUQg?si=fR4oIIQ_LH-73jEq)
- [코딩애플 — Node.js가 뭔지 알아보자 (약 5분)](https://youtu.be/pTm5E3jcOeY?si=z6zhwPS3GHO35rmu)
- [하나몬 — Node.js 개념 이해하기](https://hanamon.kr/nodejs-%EA%B0%9C%EB%85%90-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0/)

### 2. JavaScript 문법

아래 개념들을 학습하고 정리해보세요. 각종 메서드(`length`, `push` 등)는 어떤 기능인지만 훑어두면 충분합니다.

- 변수: `var`, `let`, `const`
- 자료형: Number, String, Boolean, Array, Object
- 연산자: 산술, 비교, 논리
- 조건문: `if`, `switch`
- 반복문: `for`, `while`, `for...of`
- 함수: `function`, arrow function
- 객체와 배열
- **비동기: Promise, async/await** ← 가장 중요!

#### 추천 자료

- [코어 자바스크립트](https://ko.javascript.info/js) — 가장 추천하는 자료입니다. 전부 읽을 필요는 없고 아래 파트를 중심으로 보세요:
  - 자바스크립트 기본
  - 객체: 기본
  - 자료구조와 자료형
  - 프라미스와 async, await
  - 모듈
  - (선택) 나머지 매개변수와 스프레드 문법, 오래된 var, 화살표 함수 다시 살펴보기

- [드림코딩 — JavaScript 입문 repo](https://github.com/dream-ellie/learn-javascript) — 빠르게 코드만 보고 싶을 때

### 3. Node.js 고유 기능

웹 브라우저의 JavaScript에는 없는 Node.js만의 기능들을 알아봅니다.

- `os` 모듈 — 시스템 정보 조회
- `fs` 모듈 — 파일 읽기/쓰기
- `path` 모듈 — 파일 경로 처리
- `http` 모듈 — HTTP 서버 생성

참고 자료:
- [Node.js 공식 문서](https://nodejs.org/api/)
- [Node.js — HTTP 트랜잭션 해부](https://nodejs.org/ko/docs/guides/anatomy-of-an-http-transaction)

## 실습 과제

### 과제: 영화 정보 서버 만들기

Node.js의 `http` 모듈만 사용하여 간단한 영화 정보 서버를 만들어봅시다.

`http://localhost:3000`에서 동작하는 서버를 만들되, 아래 두 가지 기능을 구현합니다.

#### 1. `GET /movies` — 영화 목록 반환

아래와 같은 데이터를 응답으로 반환합니다.

```json
{
  "movies": [
    {
      "id": 1,
      "title": "인셉션",
      "director": "크리스토퍼 놀란",
      "year": 2010
    },
    {
      "id": 2,
      "title": "기생충",
      "director": "봉준호",
      "year": 2019
    },
    {
      "id": 3,
      "title": "인터스텔라",
      "director": "크리스토퍼 놀란",
      "year": 2014
    }
  ]
}
```

#### 2. `POST /movies` — 영화 추가

Request Body로 영화 정보를 받아 목록에 추가하고, 추가된 영화 정보를 반환합니다.

```json
// Request Body
{
  "title": "라라랜드",
  "director": "데이미언 셔젤",
  "year": 2016
}

// Response
{
  "id": 4,
  "title": "라라랜드",
  "director": "데이미언 셔젤",
  "year": 2016
}
```

#### 조건 및 힌트

- `http` 모듈로 서버를 만드세요. 포트 번호는 `3000`번입니다.
- 영화 데이터는 메모리(배열)에 저장하면 됩니다. (서버를 재시작하면 초기화되어도 OK)
- 존재하지 않는 경로로 요청이 오면 `404` 상태 코드를 반환하세요.
- Request Body 파싱은 `req.on('data', ...)`, `req.on('end', ...)`를 사용합니다.
- `Content-Type` 헤더를 `application/json`으로 설정하는 것을 잊지 마세요!
- API Testing Tool(Bruno, Postman 등)로 직접 요청을 보내서 테스트해보세요.

{{% details title="정말 모르겠을 때만 펼쳐보세요 — 기본 구조 힌트" %}}

```javascript
const http = require('http');

let movies = [
  { id: 1, title: '인셉션', director: '크리스토퍼 놀란', year: 2010 },
  // ...
];

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/movies') {
    // TODO: 영화 목록 반환
  } else if (req.method === 'POST' && req.url === '/movies') {
    let body = '';
    req.on('data', chunk => (body += chunk));
    req.on('end', () => {
      // TODO: body를 파싱하고 영화 추가
    });
  } else {
    // TODO: 404 반환
  }
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

{{% /details %}}

### (선택) 도전 과제

시간이 남는다면 아래 기능도 추가해보세요:
- `GET /movies/:id` — 특정 영화 조회 (URL에서 id 파싱 필요)
- `DELETE /movies/:id` — 특정 영화 삭제
- 에러 시 적절한 상태 코드와 에러 메시지 반환
