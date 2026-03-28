---
title: "Getting Started"
weight: 1
---

# Getting Started

## 스터디 소개

이 스터디는 웹 개발의 기초부터 실무 수준의 프레임워크 활용까지를 6주간 학습하는 과정입니다.

스터디가 끝나면 다음을 할 수 있게 됩니다:
- HTTP 프로토콜과 REST API의 동작 원리를 이해한다
- Node.js와 TypeScript로 서버 프로그램을 작성한다
- NestJS 프레임워크로 구조화된 API 서버를 구축한다
- Prisma ORM을 통해 데이터베이스와 연동한다

## 실습 프로젝트: 영화 리뷰 API

6주간 하나의 프로젝트를 점진적으로 발전시킵니다.

| 주차 | 프로젝트 진행 |
|------|-------------|
| 2주차 | Node.js http 모듈로 기본 서버 구현 |
| 3주차 | Express.js + TypeScript로 영화 리뷰 REST API 구현 |
| 4주차 | NestJS로 마이그레이션 |
| 5주차 | 유효성 검사, 에러 처리, 테스트 추가 |
| 6주차 | PostgreSQL + Prisma 연동하여 최종 완성 |

## 스터디 진행 방식

1. 매주 커리큘럼에 맞춰 자료를 읽고 개인적으로 정리합니다
2. 실습 과제를 수행하고 GitHub에 올립니다
3. 스터디 시간에 학습한 내용을 공유하고 과제를 리뷰합니다

## 사전 준비

스터디를 시작하기 전에 아래 도구들을 설치해주세요.

### Visual Studio Code

개발에 사용할 코드 에디터입니다.

https://code.visualstudio.com/

### WSL (Windows 사용자만)

Windows에서 리눅스 환경을 사용할 수 있게 해주는 도구입니다. 앞으로 리눅스 명령어를 자주 사용하게 되므로 설치를 권장합니다.

```bash
wsl --install
```

설치 후 재부팅하면 Ubuntu가 자동으로 설정됩니다. 자세한 내용은 [Microsoft 공식 문서](https://learn.microsoft.com/ko-kr/windows/wsl/install)를 참고하세요.

### Node.js

#### 1. NVM 설치

nvm은 Node.js의 버전을 관리해주는 도구입니다.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

설치 후 터미널을 재시작하거나 아래 명령어를 입력합니다.

```bash
source ~/.bashrc
# zsh를 사용하는 경우: source ~/.zshrc
```

설치 확인:

```bash
nvm --version
```

#### 2. Node.js 설치

```bash
nvm install --lts
```

설치 확인:

```bash
node --version
```

### API Testing Tool

API를 직접 보내고 테스트할 수 있는 도구를 설치해주세요. 아래 중 하나를 선택하면 됩니다.

- **[Bruno](https://www.usebruno.com/downloads)** — 오픈소스, 무료로 협업 가능
- **[Postman](https://www.postman.com)** — 가장 대중적인 API 테스팅 도구

### Docker (5주차 이후 필요)

데이터베이스 실습에 사용됩니다. 미리 설치해두면 좋습니다.

https://docs.docker.com/get-docker/
