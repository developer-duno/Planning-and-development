# TASK DAG (Directed Acyclic Graph)

이 문서는 프로젝트 수행을 위한 세부 TASK들의 의존 관계를 정의합니다.

## TASK 목록 및 의존성

| ID | 제목 | 요구사항 출처 | 선행 TASK | 담당 역할 | 완료 조건 | 검증 방법 |
|---|---|---|---|---|---|---|
| T-01 | 프로젝트 환경 세팅 | PRD, 환경 요구사항 | 없음 | Architect | Next.js 프로젝트 생성 및 리포지토리 연동 | 디렉토리 구조 확인 |
| T-02 | 데이터베이스 스키마 설계 | SRS 데이터 모델 | T-01 | Architect | Supabase/Prisma 기반 ERD 및 스키마 작성 완료 | Prisma 문법 검사 |
| T-03 | API 명세서 작성 | SRS 기능 요구사항 | T-01 | Architect | Next.js API Routes 엔드포인트 정의 완료 | API 문서 확인 |
| T-04 | 백엔드 API 구현 | SRS 기능 요구사항 | T-02, T-03 | Implementer | API 로직 구현 및 Unit Test 통과 | 자동화 테스트 스크립트 실행 |
| T-05 | 프론트엔드 UI 컴포넌트 개발 | SRS 화면 플로우 | T-01 | Implementer | shadcn/ui 기반 컴포넌트 퍼블리싱 완료 | 화면 렌더링 확인 |
| T-06 | 프론트엔드-백엔드 연동 | SRS 기능 요구사항 | T-04, T-05 | Implementer | API 연동 및 데이터 표시 완료 | E2E 테스트 또는 수동 화면 테스트 |
| T-07 | 랜딩페이지 제작 | PRD 가치제안 | T-01 | Implementer | 랜딩페이지 구현 및 배포 준비 완료 | 브라우저 렌더링 확인 |

## Mermaid DAG 시각화

```mermaid
graph TD
    T-01[T-01: 프로젝트 환경 세팅] --> T-02[T-02: DB 스키마 설계]
    T-01 --> T-03[T-03: API 명세서 작성]
    T-01 --> T-05[T-05: 프론트엔드 UI 컴포넌트 개발]
    T-01 --> T-07[T-07: 랜딩페이지 제작]
    
    T-02 --> T-04[T-04: 백엔드 API 구현]
    T-03 --> T-04
    
    T-04 --> T-06[T-06: 프론트-백 연동]
    T-05 --> T-06
```

## Critical Path
프로젝트의 최소 완료 시간을 결정하는 핵심 경로는 다음과 같습니다:
`T-01` -> `T-02` (또는 `T-03`) -> `T-04` -> `T-06`
