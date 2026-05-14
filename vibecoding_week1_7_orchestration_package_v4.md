# 바이브코딩 1~7주차 기반 AI 멀티에이전트 오케스트레이션 실행 패키지 v4

이 문서는 1주차부터 7주차까지의 모든 학습 내용과 산출물을 통합하여, AI 에이전트들이 스스로 개발을 진행할 수 있도록 만든 최종 오케스트레이션 패키지입니다.

## 1. 프로젝트 개요 및 기술 스택
- **저장소**: https://github.com/developer-duno/Planning-and-development
- **기술 스택**: Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Supabase (PostgreSQL, Auth), Prisma, Vercel
- **선정 이유**: 풀스택 통합 관리 용이성, AI 코딩 도구 친화성, 무료 티어 활용 극대화

## 2. 1~7주차 프로젝트 흐름
1. **발견 (1~2주차)**: 시장 조사, 문제 정의, 타깃 고객 설정
2. **기획 (3~4주차)**: PRD, SRS, 상세 TASK 도출
3. **환경 구축 (5~6주차)**: 프로토타입, 랜딩페이지, AI 작업 규칙(Rules) 세팅
4. **오케스트레이션 (7주차)**: TASK DAG, GitHub Issue 자동화, CLI 에이전트 워크플로우 구축

## 3. 7주차 시스템 아키텍처
다중 에이전트는 다음 계층을 통해 협업합니다:
- **Planning Layer**: TASK DAG를 기반으로 작업 순서를 결정합니다.
- **Execution Layer**: 할당된 GitHub Issue를 기반으로 CLI 환경에서 코드를 구현합니다.
- **Verification Layer**: 단위 테스트와 PR 리뷰 체크리스트를 통해 품질을 보증합니다.

## 4. 부록: 생성된 핵심 산출물 목록
이 패키지에는 다음 파일들이 포함되어 있습니다:
- `research/source_registry.md`
- `research/week1_7_flow_map.md`
- `research/week7_input_package.md`
- `docs/PROJECT_BRIEF.md`
- `docs/AI_HARNESS.md`
- `docs/AGENT_RULES.md`
- `docs/TASK_DAG.md`
- `docs/GITHUB_ISSUE_PLAN.md`
- `docs/CLI_AGENT_WORKFLOW.md`
- `docs/PR_REVIEW_CHECKLIST.md`
- `docs/GATE_D1_VERIFICATION_REPORT.md`
- `prompts/issues/issue_work_prompt_template.md`

이 패키지를 기반으로 즉시 8주차 자율 개발 루프를 가동할 수 있습니다.
