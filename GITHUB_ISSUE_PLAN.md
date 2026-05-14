# GitHub Issue 자동 발행 계획

이 문서는 TASK DAG를 기반으로 GitHub Issue를 자동 발행하기 위한 계획과 템플릿을 정의합니다.

## Issue 매핑 요약

| TASK ID | Issue 제목 | Label | Assignee (Role) |
|---|---|---|---|
| T-01 | [환경설정] Next.js 프로젝트 초기 환경 세팅 | `setup`, `enhancement` | Architect |
| T-02 | [DB] Supabase 데이터베이스 스키마 설계 | `database`, `design` | Architect |
| T-03 | [API] API 명세서 작성 | `documentation`, `api` | Architect |
| T-04 | [Backend] 핵심 API 로직 구현 | `backend`, `feature` | Implementer |
| T-05 | [Frontend] UI 컴포넌트 개발 | `frontend`, `feature` | Implementer |
| T-06 | [Integration] 프론트엔드-백엔드 연동 | `integration`, `feature` | Implementer |
| T-07 | [Landing] 랜딩페이지 제작 | `frontend`, `marketing` | Implementer |

## GitHub Issue 템플릿 (Markdown)

```markdown
## 🎯 목표
[TASK의 구체적인 목표를 작성합니다.]

## 📋 요구사항 출처
- [관련 PRD/SRS 항목 링크 또는 문서명]

## ✅ 완료 조건 (Acceptance Criteria)
- [ ] 조건 1
- [ ] 조건 2

## 🔗 의존성
- **선행 Issue**: #[Issue 번호]
- **후행 Issue**: #[Issue 번호]

## 🧪 테스트 계획
- [ ] 단위 테스트 작성 및 통과
- [ ] 수동 테스트 방법 설명

## 📝 참고 자료
- [관련 기술 문서 또는 레퍼런스 링크]
```

## Issue 발행 절차 (가이드)
1. GitHub 저장소(`developer-duno/Planning-and-development`)에 연결합니다.
2. GitHub CLI(`gh issue create`) 또는 GitHub API를 사용하여 Issue를 생성합니다.
3. 생성된 Issue 번호를 기반으로 의존성 링크를 업데이트합니다.
