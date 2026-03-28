---
title: "5주차: NestJS 심화"
weight: 6
---

# 5주차: NestJS 심화

지난주에 NestJS의 기본 구조(Module, Controller, Service)를 익혔다면, 이번 주에는 실무에서 꼭 필요한 기능들을 추가합니다: 입력값 검증(Pipe + DTO), 커스텀 에러 처리(Exception Filter), 그리고 테스트 코드 작성입니다.

## 공부할 내용

### 1. NestJS 심화 기능

[NestJS 공식 문서](https://docs.nestjs.com/)의 **Overview** 섹션에서 아래 부분을 추가로 학습합니다:

- **Pipes** — 요청 데이터의 변환과 유효성 검사
- **Guards** — 인증/인가 체크
- **Interceptors** — 요청/응답을 가로채서 로직 추가
- **Custom decorators** — 자신만의 데코레이터 만들기

그리고 **Fundamentals** 섹션에서:
- **Testing** — 유닛 테스트 작성법

### 2. Pipe와 DTO

**DTO(Data Transfer Object)** 는 데이터의 형태를 정의하는 클래스입니다. `class-validator`와 함께 사용하면 요청 데이터의 유효성을 자동으로 검사할 수 있습니다.

```typescript
// create-movie.dto.ts
import { IsString, IsInt, Min, Max } from 'class-validator';

export class CreateMovieDto {
  @IsString()
  title: string;

  @IsString()
  director: string;

  @IsInt()
  @Min(1888)
  year: number;

  @IsString()
  genre: string;
}
```

#### 왜 Interface가 아닌 Class로 만들까?

TypeScript의 Interface는 컴파일 후 사라지지만, Class는 런타임에도 남아있습니다. `class-validator`가 런타임에 유효성 검사를 수행하려면 Class가 필요합니다.

#### 참고 자료
- [NestJS — Pipes (Binding Pipes)](https://docs.nestjs.com/pipes#binding-pipes)
- [NestJS — Class Validator](https://docs.nestjs.com/pipes#class-validator)
- [class-validator GitHub — Usage](https://github.com/typestack/class-validator#usage)

### 3. 테스트 코드

소프트웨어 테스트는 코드가 의도대로 동작하는지 자동으로 검증하는 방법입니다.

- **Unit Test**: 개별 함수/클래스 단위로 테스트
- **Integration Test**: 여러 모듈이 함께 동작하는 것을 테스트
- **E2E Test**: 실제 HTTP 요청을 보내서 전체 흐름을 테스트

이번 주에는 **Unit Test**를 중심으로 작성합니다.

#### 참고 자료
- [NestJS — Testing](https://docs.nestjs.com/fundamentals/testing)
- [NestJS Unit Testing 예시](https://jhyeok.com/nestjs-unit-test/)
- [NestJS Unit Test with JEST](https://velog.io/@hkja0111/NestJS-10-Unit-Test-JEST)

## 실습 과제

### 과제: 영화 리뷰 API 강화

4주차에 만든 NestJS 프로젝트에 유효성 검사, 에러 처리, 테스트를 추가합니다.

### 1. DTO + Validation Pipe 적용

#### 패키지 설치

```bash
npm install class-validator class-transformer
```

#### `main.ts`에 글로벌 파이프 등록

```typescript
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,         // DTO에 정의되지 않은 필드 제거
    forbidNonWhitelisted: true, // 정의되지 않은 필드가 있으면 에러
    transform: true,         // 자동 타입 변환
  }));
  await app.listen(3000);
}
```

#### 만들어야 할 DTO

- `CreateMovieDto` — 영화 생성 시 입력 검증
  - `title`: 문자열, 필수
  - `director`: 문자열, 필수
  - `year`: 정수, 1888 이상
  - `genre`: 문자열, 필수

- `UpdateMovieDto` — 영화 수정 시 (모든 필드 선택적)
  - `PartialType(CreateMovieDto)`를 활용해보세요 ([참고](https://docs.nestjs.com/openapi/mapped-types#partial))

- `CreateReviewDto` — 리뷰 생성 시 입력 검증
  - `author`: 문자열, 필수
  - `content`: 문자열, 필수, 최소 10자
  - `rating`: 정수, 1~5 사이

### 2. ParseIntPipe 적용

URL 파라미터의 타입을 검증합니다.

```typescript
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.movieService.findOne(id);
}
```

이렇게 하면 `/movies/abc` 같은 잘못된 요청이 자동으로 `400 Bad Request`로 처리됩니다.

### 3. Unit Test 작성

`movie.service.spec.ts` 파일에 MovieService의 유닛 테스트를 작성합니다.

최소 아래 케이스를 테스트해주세요:

```typescript
describe('MovieService', () => {
  // 서비스 인스턴스가 정상적으로 생성되는지
  it('should be defined', () => { ... });

  // 영화 목록 조회가 배열을 반환하는지
  describe('findAll', () => { ... });

  // 존재하는 영화를 정상 조회하는지
  describe('findOne', () => {
    it('should return a movie', () => { ... });

    // 존재하지 않는 영화 조회 시 NotFoundException을 throw하는지
    it('should throw NotFoundException', () => { ... });
  });

  // 영화 생성이 정상 동작하는지
  describe('create', () => { ... });

  // 영화 삭제가 정상 동작하는지
  describe('remove', () => { ... });
});
```

테스트 실행:

```bash
npm run test           # 전체 테스트
npm run test:watch     # 변경 감지 모드
npm run test:cov       # 커버리지 리포트
```

### 4. (선택) Custom Exception Filter

에러 응답 형식을 통일하는 커스텀 Exception Filter를 만들어보세요.

```typescript
// http-exception.filter.ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const status = exception.getStatus();

    response.status(status).json({
      success: false,
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
    });
  }
}
```

### (선택) 추가 도전 과제

- ReviewService에 대한 유닛 테스트도 작성
- E2E 테스트 작성 (`test/app.e2e-spec.ts`)
- Guard를 활용한 간단한 API 키 인증 구현
