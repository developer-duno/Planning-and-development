# Project Brief

## 프로젝트 개요

**프로젝트명**: Planning-and-Development  
**목표**: AI 기획/개발 교육과정(바이브코딩 1~7주차)의 전체 산출물을 체계적으로 관리하고, AI 멀티에이전트 오케스트레이션 기반의 MVP 개발 인프라를 구축하는 것입니다.

**GitHub 저장소**: https://github.com/developer-duno/Planning-and-development

## 기술 스택 선정

프로젝트의 특성(AI 기획/개발 교육과정 기반, MVP 빠른 구현, 1인 또는 소규모 팀 운영)을 고려하여 다음과 같이 기술 스택을 선정합니다.

| 영역 | 기술 | 선정 근거 |
|---|---|---|
| **프론트엔드** | Next.js 14 (App Router) + TypeScript | SSR/SSG 지원으로 SEO 최적화, 풀스택 통합 가능, AI 코딩 도구와의 호환성 우수 |
| **UI 프레임워크** | Tailwind CSS + shadcn/ui | 빠른 프로토타이핑, 일관된 디자인 시스템, 커스터마이징 용이 |
| **백엔드** | Next.js API Routes + Prisma ORM | 별도 서버 없이 풀스택 구현 가능, 타입 안전성 보장 |
| **데이터베이스** | PostgreSQL (Supabase) | 무료 티어 제공, 실시간 기능, Auth 내장, 확장성 |
| **인증** | Supabase Auth (OAuth 2.0) | Google/GitHub 소셜 로그인, 세션 관리 자동화 |
| **배포** | Vercel | Next.js 최적화 배포, 무료 티어, CI/CD 자동화 |
| **AI 연동** | OpenAI API (GPT-4.1) | 프로젝트 내 AI 기능 구현 시 활용 |
| **상태 관리** | Zustand | 경량, 보일러플레이트 최소, TypeScript 친화적 |
| **테스트** | Vitest + Playwright | 단위 테스트 및 E2E 테스트 커버리지 확보 |
| **패키지 매니저** | pnpm | 빠른 설치 속도, 디스크 효율성 |
| **코드 품질** | ESLint + Prettier + Husky | 일관된 코드 스타일, 커밋 전 자동 검사 |

## 선정 철학

기술 스택 선정 시 다음 원칙을 적용했습니다.

1. **단일 언어 통일 (TypeScript)**: 프론트엔드와 백엔드 모두 TypeScript를 사용하여 컨텍스트 전환 비용을 최소화하고, AI 에이전트가 일관된 코드를 생성할 수 있도록 합니다.

2. **풀스택 프레임워크 우선**: Next.js를 채택하여 프론트엔드, 백엔드, API를 하나의 프로젝트에서 관리합니다. 이는 1인 개발자 또는 AI 에이전트가 전체 시스템을 파악하기에 최적입니다.

3. **무료 티어 활용 극대화**: Vercel, Supabase 등 무료 티어가 충분한 서비스를 선택하여 초기 비용 없이 MVP를 배포할 수 있습니다.

4. **AI 코딩 도구 친화성**: Next.js + TypeScript + Tailwind 조합은 Claude, Cursor, GitHub Copilot 등 AI 코딩 도구들이 가장 잘 지원하는 스택입니다.

5. **확장 가능성**: MVP 이후 사용자가 증가하더라도 Vercel의 Edge Functions, Supabase의 실시간 기능 등으로 자연스럽게 확장할 수 있습니다.
