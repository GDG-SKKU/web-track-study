---
title: "3주차: Express.js & TypeScript"
weight: 4
---

# 3주차: Express.js & TypeScript

이번 주에는 두 가지를 한꺼번에 다룹니다: Node.js의 웹 프레임워크인 **Express.js**와 JavaScript의 타입 확장판인 **TypeScript**입니다.

Express.js를 사용하면 순수 `http` 모듈보다 훨씬 편리하게 웹 서버를 만들 수 있고, TypeScript를 사용하면 타입 안전성 덕분에 버그를 미리 잡을 수 있습니다.

## 공부할 내용

### 1. Express.js

Express.js는 Node.js의 `http` 모듈 위에 구축된 웹 프레임워크입니다. 지난주에 `http` 모듈로 서버를 만들면서 느꼈던 불편함(body 파싱, 라우팅 분기, 에러 처리 등)을 Express가 깔끔하게 해결해줍니다.

다음 개념들을 공부하세요:
- Express.js 설치와 실행
- 라우팅 (`app.get()`, `app.post()` 등)
- JSON 요청/응답 처리
- 미들웨어
- 오류 처리

#### 추천 자료
- [Express.js 공식 문서](https://expressjs.com/ko/) — '시작하기'와 '안내서'의 라우팅, 미들웨어, 오류 처리 부분
- [생활코딩 — Express.js 강의](https://opentutorials.org/course/3370) — 오래되었지만 기본 개념 잡기에 좋습니다

### 2. npm, package.json, 모듈 시스템

Node.js 생태계의 핵심 도구와 개념들을 익힙니다.

- `npm` CLI 기본 명령어: `init`, `install`, `run`, `npx`
- `node_modules`, `package.json`, `package-lock.json`의 역할
- CommonJS vs ESModule의 차이

#### 추천 자료
- [Fireship — JavaScript Modules in 100 Seconds (약 2분)](https://youtu.be/qgRUr-YUk1Q?si=HMhLnfetlbfIExcN)
- [JavaScript Module System (글)](https://velog.io/@doondoony/JavaScript-Module-System)
- [모듈화와 npm (글)](https://poiemaweb.com/nodejs-npm)
- [package.json과 package-lock.json의 차이 (글)](https://velog.io/@songyouhyun/Package.json과-Package-lock.json의-차이)

### 3. TypeScript

TypeScript는 JavaScript에 정적 타입 문법을 추가한 언어입니다. 컴파일 과정이 추가되지만, 코드 작성 시점에 타입 오류를 잡아주기 때문에 규모가 커질수록 생산성이 높아집니다.

#### 왜 TypeScript를 쓸까?
- [Why TypeScript? (타입스크립트 핸드북)](https://joshua1988.github.io/ts/why-ts.html)
- [TypeScript는 어떻게 공부해야 하나요? (요즘IT)](https://yozm.wishket.com/magazine/detail/1376/)

#### TypeScript 문법 학습
- [TypeScript 핸드북](https://joshua1988.github.io/ts/) — **Fundamentals** 부분 중심으로
- [TypeScript Playground](https://www.typescriptlang.org/play) — 직접 코드를 실행해볼 수 있습니다
- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/handbook/) — 필요한 부분만 참고

## 실습 과제

### 과제: 영화 리뷰 REST API (Express + TypeScript)

Express.js와 TypeScript를 사용하여 영화 리뷰 REST API를 구현합니다. 이 과제부터 6주차까지 계속 발전시켜 나갈 프로젝트입니다!

### 환경 설정

```bash
mkdir movie-review-api && cd movie-review-api
npm init -y
npm install express
npm install -D typescript @types/node @types/express ts-node nodemon
```

`tsconfig.json` 생성:

```bash
npx tsc --init
```

아래처럼 수정해주세요:

```json
{
  "compilerOptions": {
    "strict": true,
    "module": "commonjs",
    "target": "ES6",
    "esModuleInterop": true,
    "outDir": "./dist",
    "baseUrl": "./src",
    "sourceMap": true
  },
  "exclude": ["node_modules", "dist"]
}
```

`package.json`의 `scripts`:

```json
{
  "scripts": {
    "build": "npx tsc",
    "start": "node dist/app.js",
    "dev": "nodemon --exec ts-node src/app.ts"
  }
}
```

### 데이터 구조

아래 인터페이스를 참고하여 타입을 정의하세요.

```typescript
interface Movie {
  id: number;
  title: string;
  director: string;
  year: number;
  genre: string;
}

interface Review {
  id: number;
  movieId: number;
  author: string;
  content: string;
  rating: number; // 1~5
  createdAt: string;
}
```

데이터는 아직 DB를 쓰지 않으니 메모리(배열)에 저장합니다.

### 구현할 Endpoint

#### 영화 API

| 메서드 | 경로 | 설명 |
|--------|------|------|
| `GET` | `/movies` | 전체 영화 목록 조회 |
| `GET` | `/movies/:id` | 특정 영화 조회 |
| `POST` | `/movies` | 영화 등록 |
| `PATCH` | `/movies/:id` | 영화 정보 수정 |
| `DELETE` | `/movies/:id` | 영화 삭제 |

#### 리뷰 API

| 메서드 | 경로 | 설명 |
|--------|------|------|
| `GET` | `/movies/:movieId/reviews` | 특정 영화의 리뷰 목록 조회 |
| `POST` | `/movies/:movieId/reviews` | 특정 영화에 리뷰 작성 |
| `DELETE` | `/movies/:movieId/reviews/:id` | 리뷰 삭제 |

#### 에러 처리

- 존재하지 않는 영화/리뷰에 접근 → `404`
- 필수 필드 누락 → `400`
- 이미 존재하는 영화 등록 시도 → `409`

#### 응답 예시

```json
// GET /movies/1
{
  "id": 1,
  "title": "인셉션",
  "director": "크리스토퍼 놀란",
  "year": 2010,
  "genre": "SF"
}

// GET /movies/1/reviews
{
  "reviews": [
    {
      "id": 1,
      "movieId": 1,
      "author": "영화덕후",
      "content": "꿈 속의 꿈, 놀란 감독의 걸작",
      "rating": 5,
      "createdAt": "2024-01-15T09:00:00.000Z"
    }
  ],
  "averageRating": 5
}
```

### 요구 사항

- TypeScript를 사용하세요 (`.ts` 파일)
- `routes` 폴더를 만들어 라우팅을 분리해보세요
- `PUT`과 `PATCH`의 차이를 이해하고 `PATCH`를 사용하세요
- 리뷰 목록 조회 시 평균 평점(`averageRating`)도 함께 반환하세요
- Bruno 또는 Postman으로 모든 API를 테스트해보세요

### (선택) 도전 과제

- `GET /movies?genre=SF&year=2010` — 쿼리 파라미터로 필터링
- 요청 로깅 미들웨어 구현 (요청 메서드, URL, 시간 출력)
- rating은 1~5 사이의 정수만 허용하도록 검증
