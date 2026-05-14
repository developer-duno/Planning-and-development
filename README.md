# Planning-and-Development

바이브코딩 1~7주차 기반 AI 멀티에이전트 오케스트레이션 실행 패키지 v4

## 프로젝트 개요

이 저장소는 AI 기획/개발 교육과정(바이브코딩 1~7주차)의 전체 산출물을 체계적으로 관리하고, AI 멀티에이전트 오케스트레이션 기반의 MVP 개발 인프라를 구축하기 위한 프로젝트입니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| 프론트엔드 | Next.js 14 (App Router) + TypeScript + Tailwind CSS + shadcn/ui |
| 백엔드 | Next.js API Routes + Prisma ORM |
| 데이터베이스 | PostgreSQL (Supabase) |
| 인증 | Supabase Auth |
| 배포 | Vercel |
| 테스트 | Vitest + Playwright |

## 디렉토리 구조

```
/docs          - 프로젝트 핵심 문서 (PRD, SRS, TASK DAG 등)
/prompts       - AI 에이전트 작업 프롬프트
/github        - GitHub Issue 관련 파일
/research      - 리서치 및 출처 관리
/logs          - 작업 로그
/.github       - GitHub 템플릿
```

## 시작하기

1. 이 저장소를 클론합니다.
2. `/docs/PROJECT_BRIEF.md`에서 기술 스택과 프로젝트 개요를 확인합니다.
3. `/docs/TASK_DAG.md`에서 작업 순서를 파악합니다.
4. `/docs/CLI_AGENT_WORKFLOW.md`에 따라 AI 에이전트 작업 루프를 시작합니다.

## 라이선스

MIT
