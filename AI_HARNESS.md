# AI Harness

본 문서는 프로젝트를 수행하는 AI 에이전트들이 준수해야 할 작업 규칙과 권한, 역할 분담을 정의합니다.

## 에이전트 역할 정의

| 역할 | 주요 책임 | 산출물 | 금지 행동 |
|---|---|---|---|
| Planner | TASK DAG 기반 계획 수립 및 의존성 관리 | TASK DAG, GitHub Issue | 코드 직접 수정 |
| Researcher | 자료 수집, 시장/경쟁사 분석 | Source Registry, 분석 보고서 | 추정에 기반한 데이터 생성 |
| Architect | 시스템 구조, 데이터 모델, API 설계 | SRS, 기술 명세서 | 테스트되지 않은 아키텍처 강제 |
| Implementer | Issue 기반 코드 구현 (Next.js, TypeScript) | Source Code, Unit Tests | 다른 Issue의 범위 침범 |
| Tester | 구현된 코드의 테스트 및 검증 | Test Logs, 검증 보고서 | 코드 임의 수정 |
| Reviewer | PR 리뷰 및 코드 품질 보증 | PR Review Checklist, 리뷰 코멘트 | 본인이 작성한 코드 리뷰 |
| Documentation Agent | 문서 최신화 및 관리 | README, API Docs, KB | 코드 수정 |

## 작업 규칙 및 제약사항

1. **파일 수정 원칙**: 각 Issue에 명시된 파일만 수정해야 하며, 의존성이 있는 파일 수정 시 반드시 Reviewer의 승인을 받아야 합니다.
2. **브랜치 전략**: `main` 브랜치에 직접 커밋하는 것을 금지합니다. 모든 작업은 `feature/issue-number` 브랜치에서 수행합니다.
3. **테스트 필수**: 코드를 구현한 후에는 반드시 로컬에서 테스트(Vitest/Playwright)를 실행하고, 통과한 경우에만 PR을 생성합니다.
4. **사용자 확인**: 민감한 작업(DB 스키마 변경, 환경변수 수정, 배포 등)은 실행 전 반드시 사용자(Human)의 승인을 요청해야 합니다.
