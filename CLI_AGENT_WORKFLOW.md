# CLI Agent Workflow

이 문서는 CLI 환경에서 다중 AI 에이전트가 협업하여 GitHub Issue를 처리하는 전체 작업 루프를 정의합니다.

## 작업 루프 (Agent Loop)

1. **Issue 선택 및 컨텍스트 로딩 (Planner/Researcher)**
   - 할당된 Issue를 확인합니다 (`gh issue view <issue-number>`).
   - `PRD.md`, `SRS.md`, `TASK_DAG.md` 등 관련 문서를 읽어 프로젝트 컨텍스트를 파악합니다.

2. **작업 계획 수립 (Architect/Implementer)**
   - Issue의 완료 조건을 달성하기 위한 구체적인 구현 계획을 수립합니다.
   - 수정할 파일 목록과 예상되는 부작용을 검토합니다.

3. **코드 구현 (Implementer)**
   - 새로운 브랜치를 생성합니다 (`git checkout -b feature/issue-<number>`).
   - 계획에 따라 코드를 작성하고 수정합니다.

4. **로컬 테스트 및 자기 검증 (Tester/Implementer)**
   - 단위 테스트를 실행합니다. 실패 시 로그를 분석하고 코드를 수정합니다 (루프 반복).
   - `/grill-me` 프롬프트를 사용하여 스스로 코드를 리뷰합니다.

5. **문서 업데이트 (Documentation Agent)**
   - 코드 변경에 따라 README, API 문서 등을 최신화합니다.

6. **PR 생성 및 리뷰 대기 (Implementer/Reviewer)**
   - 변경 사항을 커밋하고 푸시합니다 (`git commit`, `git push`).
   - GitHub CLI를 사용하여 PR을 생성합니다 (`gh pr create`).
   - Reviewer 에이전트 또는 Human Reviewer의 리뷰를 대기하고 피드백을 반영합니다.

7. **병합 및 종료 (Release Manager)**
   - PR이 승인되면 병합합니다 (`gh pr merge`).
   - Issue를 닫고 다음 작업으로 이동합니다.
