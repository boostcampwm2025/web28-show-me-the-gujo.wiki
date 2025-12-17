# ADR-008: 어떤 기술스택을 구성할지

## Status
- `제안됨`

## Context
- 프로토타입 개발이 필요하다.
- 프로젝트 초기 세팅을 해야한다.

## Decision
프로토타입 개발 환경
- 프론트엔드 nextjs
- 백엔드 express (프로토타입)
- 패키지 관리 도구 pnpm
- 모노레포 빌드 도구 turborepo

## Considered Options
- nestjs vs express
- pnpm vs npm

## Consequences
- 프로토타입 단계는 DB 사용이 필요하지 않고 단순 API 서버 역할이 요구된다. Express는 경량 프레임워크로, 빠르게 프로토타입을 구축하는 데 적합하다.
- 향후 NestJS 사용을 고려한다. NestJS는 모두가 정해진 구조를 따르기 때문에 코드를 이해하기 쉽고, 추후 TypeORM 등 복잡한 DB 연동에 유리하다.
- pnpm은 모노레포 환경에서 특히 의존성 관리 속도가 빠르다.
- turborepo는 변경된 파일만 다시 빌드하고 캐싱하여 빌드 속도를 향상시킨다.