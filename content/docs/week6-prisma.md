---
title: "6주차: Prisma & 데이터베이스"
weight: 7
---

# 6주차: Prisma & 데이터베이스

지금까지 데이터를 메모리(배열)에 저장했기 때문에 서버를 재시작하면 데이터가 사라졌습니다. 이번 주에는 **PostgreSQL** 데이터베이스와 **Prisma** ORM을 연동하여 데이터를 영구 저장하고, 6주간의 프로젝트를 완성합니다!

## 공부할 내용

### 1. ORM이란?

ORM(Object-Relational Mapping)은 프로그래밍 언어의 객체와 데이터베이스의 테이블을 매핑해주는 도구입니다. SQL을 직접 작성하지 않고도 데이터베이스를 조작할 수 있게 해줍니다.

- [ORM이 뭘까? (velog)](https://velog.io/@gndan4/ORM이란)

### 2. Prisma

Prisma는 Node.js & TypeScript를 위한 차세대 ORM입니다. 스키마 파일을 기반으로 타입 안전한 데이터베이스 클라이언트를 자동 생성해줍니다.

#### Prisma의 핵심 구성 요소

- **Prisma Schema** — 데이터 모델을 정의하는 파일
- **Prisma Migrate** — 스키마 변경을 데이터베이스에 반영
- **Prisma Client** — 자동 생성되는 타입 안전한 쿼리 빌더
- **Prisma Studio** — 데이터를 시각적으로 확인할 수 있는 웹 UI

#### 참고 자료
- [Prisma — What is Prisma?](https://www.prisma.io/docs/orm/overview/introduction/what-is-prisma) ⭐️ 꼭 읽어보세요
- [Prisma Schema 개요](https://www.prisma.io/docs/orm/prisma-schema/overview)
- [Prisma CRUD](https://www.prisma.io/docs/orm/prisma-client/queries/crud)
- [Prisma Playground](https://playground.prisma.io) — 웹에서 직접 테스트
- [Is Prisma an ORM?](https://www.prisma.io/docs/orm/overview/prisma-in-your-stack/is-prisma-an-orm)

## 실습 과제

### 과제: PostgreSQL + Prisma로 최종 API 완성

5주차에 만든 NestJS 프로젝트에 데이터베이스를 연동합니다.

### 환경 설정

#### 1. Docker로 PostgreSQL 실행

프로젝트 루트에 `docker-compose.yml`을 생성합니다:

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16
    restart: always
    environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=mypassword
      - POSTGRES_DB=movie_review
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - '5432:5432'

volumes:
  postgres_data:
```

```bash
docker compose up -d
```

Docker GUI 또는 터미널에서 컨테이너가 정상 실행되는지 확인하세요.

> 이후 과정에서 DB 연결 오류가 발생한다면, Docker 컨테이너가 실행 중인지 먼저 확인해주세요.

#### 2. Prisma 설치 및 초기화

```bash
npm install -D prisma
npm install @prisma/client
npx prisma init
```

#### 3. 환경 변수 설정

`.env` 파일이 자동 생성됩니다. 아래처럼 수정하세요:

```
DATABASE_URL="postgresql://myuser:mypassword@localhost:5432/movie_review"
```

#### 4. Prisma Schema 작성

`prisma/schema.prisma`를 아래처럼 수정합니다:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Movie {
  id        Int      @id @default(autoincrement())
  title     String   @unique
  director  String
  year      Int
  genre     String
  reviews   Review[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Review {
  id        Int      @id @default(autoincrement())
  author    String
  content   String
  rating    Int
  movie     Movie    @relation(fields: [movieId], references: [id], onDelete: Cascade)
  movieId   Int
  createdAt DateTime @default(now())
}
```

> `Movie`와 `Review`가 1:N 관계로 연결되어 있는 것을 확인하세요! `onDelete: Cascade`는 영화가 삭제되면 해당 영화의 리뷰도 함께 삭제된다는 뜻입니다.

#### 5. 마이그레이션 실행

```bash
npx prisma migrate dev --name init
```

`Your database is now in sync with your schema`라는 메시지가 뜨면 성공입니다.

#### 6. Seed 데이터 추가

`prisma/seed.ts`를 생성합니다:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  const inception = await prisma.movie.upsert({
    where: { title: '인셉션' },
    update: {},
    create: {
      title: '인셉션',
      director: '크리스토퍼 놀란',
      year: 2010,
      genre: 'SF',
      reviews: {
        create: [
          {
            author: '영화덕후',
            content: '꿈 속의 꿈, 놀란 감독의 걸작입니다.',
            rating: 5,
          },
        ],
      },
    },
  });

  const parasite = await prisma.movie.upsert({
    where: { title: '기생충' },
    update: {},
    create: {
      title: '기생충',
      director: '봉준호',
      year: 2019,
      genre: '스릴러',
      reviews: {
        create: [
          {
            author: '시네필',
            content: '한국 영화의 역사를 새로 쓴 작품이라고 생각합니다.',
            rating: 5,
          },
          {
            author: '일반관객',
            content: '반전이 너무 좋았어요. 여러번 볼수록 재밌어요.',
            rating: 4,
          },
        ],
      },
    },
  });

  const interstellar = await prisma.movie.upsert({
    where: { title: '인터스텔라' },
    update: {},
    create: {
      title: '인터스텔라',
      director: '크리스토퍼 놀란',
      year: 2014,
      genre: 'SF',
    },
  });

  console.log({ inception, parasite, interstellar });
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

`package.json`에 추가:

```json
{
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```

```bash
npx prisma db seed
```

#### 7. NestJS에 Prisma 연결

```bash
npx nest generate module prisma
npx nest generate service prisma
```

`prisma.service.ts`:

```typescript
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

`prisma.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

각 모듈에서 `PrismaModule`을 import하고, Service에서 `PrismaService`를 주입받아 사용합니다:

```typescript
// movie.module.ts
@Module({
  imports: [PrismaModule],
  controllers: [MovieController],
  providers: [MovieService],
})
export class MovieModule {}

// movie.service.ts
@Injectable()
export class MovieService {
  constructor(private prisma: PrismaService) {}

  async findAll() {
    return this.prisma.movie.findMany({
      include: { reviews: true },
    });
  }

  // ... 나머지 CRUD 메서드 구현
}
```

### 구현 요구 사항

기존 메모리 배열 기반의 CRUD를 Prisma 쿼리로 교체합니다.

| 기존 (배열) | Prisma |
|------------|--------|
| `movies.find(...)` | `prisma.movie.findUnique(...)` |
| `movies.push(...)` | `prisma.movie.create(...)` |
| `movies.filter(...)` | `prisma.movie.findMany({ where: ... })` |
| 배열 수정 | `prisma.movie.update(...)` |
| 배열에서 제거 | `prisma.movie.delete(...)` |

#### 추가 구현 사항

- 리뷰 목록 조회 시 평균 평점 계산: `prisma.review.aggregate({ _avg: { rating: true } })`를 활용
- 영화 조회 시 리뷰도 함께 반환: `include: { reviews: true }`
- 중복 영화 등록 시 적절한 에러 처리 (Prisma의 unique constraint 에러 핸들링)

### 유용한 도구

```bash
npx prisma studio    # 브라우저에서 DB 데이터 확인 (포트 5555)
```

### (선택) 도전 과제

- 영화 검색 API: `GET /movies?search=놀란` — 제목이나 감독으로 검색
- 정렬: `GET /movies?sort=year&order=desc` — 연도순, 평점순 등
- 페이지네이션: `GET /movies?page=1&limit=10`
- 리뷰 작성 시 같은 영화에 같은 author가 중복 리뷰를 남기지 못하도록 제한

---

## 수고하셨습니다!

6주간의 스터디를 통해 웹 백엔드 개발의 핵심을 학습했습니다.

**여기서 배운 것들:**
- HTTP 프로토콜과 REST API 설계
- Node.js와 JavaScript/TypeScript
- Express.js 웹 프레임워크
- NestJS를 활용한 구조화된 백엔드 개발
- Prisma ORM을 통한 데이터베이스 연동

이 기초 위에 인증/인가, 캐싱, 배포, CI/CD 등을 추가로 학습하면 실무 수준의 백엔드 개발자로 성장할 수 있습니다.
