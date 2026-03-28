---
title: "4주차: NestJS 기초"
weight: 5
---

# 4주차: NestJS 기초

NestJS는 Node.js 위에서 동작하는 TypeScript 기반의 백엔드 프레임워크입니다. Express.js를 내부적으로 래핑하여 동작하며, 모듈 시스템, 의존성 주입, 데코레이터 기반 라우팅 등 체계적인 구조를 제공합니다.

이번 주에는 NestJS의 기본 구조를 이해하고, 지난주의 Express 코드를 NestJS로 마이그레이션합니다.

## 공부할 내용

### 1. 왜 NestJS인가?

Express.js만으로도 서버를 만들 수 있는데, 왜 NestJS를 쓸까요?

Express는 자유도가 높지만, 프로젝트가 커지면 폴더 구조, 의존성 관리, 에러 처리 등이 개발자마다 제각각이 됩니다. NestJS는 이런 문제를 일관된 아키텍처로 해결합니다.

> Under the hood, Nest makes use of robust HTTP Server frameworks like Express (the default) and optionally can be configured to use Fastify as well!
> — [NestJS 공식문서](https://docs.nestjs.com/)

- [Node.js의 새로운 파트너 NestJS는 왜 탄생했을까? (골든래빗)](https://goldenrabbit.co.kr/2023/06/05/nestjs/)

### 2. NestJS 핵심 개념

NestJS 공식 문서를 중심으로 학습합니다. 공식 문서가 잘 정리되어 있으니 이걸 중심으로 보세요!

[NestJS 공식 문서](https://docs.nestjs.com/)의 **Overview** 섹션에서 아래 부분을 학습합니다:

- **First steps** — 프로젝트 생성과 기본 구조
- **Controllers** — 요청을 받아 응답을 반환하는 역할
- **Providers / Services** — 비즈니스 로직을 담당하는 역할
- **Modules** — 관련된 기능들을 묶는 단위
- **Middleware** — 요청/응답 파이프라인에 끼워넣는 로직
- **Exception Filters** — 에러 처리

#### 핵심 개념 요약

```
Module (기능 묶음)
  ├── Controller (요청 처리)
  └── Service (비즈니스 로직)
```

- **Module**: 관련된 Controller와 Service를 하나로 묶는 단위
- **Controller**: HTTP 요청을 받고, Service에 로직을 위임하고, 결과를 응답으로 반환
- **Service**: 실제 데이터 처리, 비즈니스 로직을 담당
- **의존성 주입(DI)**: Service를 Controller에 자동으로 연결해주는 NestJS의 핵심 패턴

#### 참고 자료
- 공식 문서가 어려우면: [인프런 — 탄탄한 백엔드 NestJS, 기초부터 심화까지](https://www.inflearn.com/course/탄탄한-백엔드-네스트)

## 실습 과제

### 과제: Express → NestJS 마이그레이션

3주차에 만든 영화 리뷰 API를 NestJS로 옮깁니다.

### 환경 설정

```bash
# NestJS CLI 설치
npm i -g @nestjs/cli

# 새 프로젝트 생성
nest new movie-review-nest

# 프로젝트 디렉토리로 이동
cd movie-review-nest
```

리소스 생성 (기본 CRUD 컴포넌트를 한번에 만들 수 있습니다):

```bash
# Movie 리소스
nest g resource movie
# REST API 선택, CRUD entry points 생성 여부 Yes 선택

# Review 리소스
nest g resource review
```

또는 하나씩 생성할 수도 있습니다:

```bash
nest g mo movie      # 모듈
nest g co movie      # 컨트롤러
nest g s movie       # 서비스
```

서버 실행:

```bash
npm run start:dev    # 파일 변경 시 자동 재시작
```

### 구현 요구 사항

3주차에 만든 모든 API를 NestJS 구조로 옮겨주세요.

#### 영화 API (`MovieController` + `MovieService`)

| 데코레이터 | 경로 | 설명 |
|-----------|------|------|
| `@Get()` | `/movies` | 전체 영화 목록 조회 |
| `@Get(':id')` | `/movies/:id` | 특정 영화 조회 |
| `@Post()` | `/movies` | 영화 등록 |
| `@Patch(':id')` | `/movies/:id` | 영화 정보 수정 |
| `@Delete(':id')` | `/movies/:id` | 영화 삭제 |

#### 리뷰 API (`ReviewController` + `ReviewService`)

| 데코레이터 | 경로 | 설명 |
|-----------|------|------|
| `@Get()` | `/movies/:movieId/reviews` | 리뷰 목록 + 평균 평점 |
| `@Post()` | `/movies/:movieId/reviews` | 리뷰 작성 |
| `@Delete(':id')` | `/movies/:movieId/reviews/:id` | 리뷰 삭제 |

#### 포인트

- 데이터는 여전히 메모리(배열)에 저장합니다 (DB는 6주차에!)
- Controller에는 비즈니스 로직을 넣지 않고, Service에 위임합니다
- 존재하지 않는 리소스 접근 시 `NotFoundException`을 throw합니다

#### NestJS에서의 에러 처리 예시

```typescript
import { NotFoundException } from '@nestjs/common';

// Service에서
findOne(id: number): Movie {
  const movie = this.movies.find(m => m.id === id);
  if (!movie) {
    throw new NotFoundException(`Movie with id ${id} not found`);
  }
  return movie;
}
```

### 프로젝트 구조 참고

```
src/
├── app.module.ts           # 루트 모듈
├── main.ts                 # 엔트리 포인트
├── movie/
│   ├── movie.module.ts
│   ├── movie.controller.ts
│   ├── movie.service.ts
│   └── entities/
│       └── movie.entity.ts # Movie 인터페이스/타입
└── review/
    ├── review.module.ts
    ├── review.controller.ts
    ├── review.service.ts
    └── entities/
        └── review.entity.ts
```

### (선택) 도전 과제

- 요청 로깅 미들웨어 구현 (`@Injectable()`, `NestMiddleware`)
- 글로벌 예외 필터 적용하여 에러 응답 형식 통일
