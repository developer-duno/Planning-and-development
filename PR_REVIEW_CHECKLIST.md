# PR Review Checklist

이 문서는 생성된 Pull Request(PR)를 리뷰하고 승인하기 위한 기준을 정의합니다.

## Reviewer 역할 구분
- **Reviewer Agent**: 코드 스타일, 정적 분석, 단위 테스트 통과 여부 등 자동화 가능한 항목 점검
- **Human Reviewer**: 비즈니스 로직의 정확성, 아키텍처 적합성, 보안 취약점 등 고차원적인 검토 및 최종 승인

## 📝 PR 리뷰 체크리스트

### 1. 요구사항 충족 (Business Logic)
- [ ] PR이 연관된 Issue의 Acceptance Criteria를 모두 만족하는가?
- [ ] 예외 처리 및 엣지 케이스가 고려되었는가?

### 2. 코드 품질 및 아키텍처 (Code Quality & Architecture)
- [ ] 클린 코드 원칙을 준수하고 가독성이 좋은가?
- [ ] 중복 코드가 없으며 재사용 가능한 구조인가?
- [ ] 프로젝트의 아키텍처 및 디자인 패턴을 따르고 있는가?

### 3. 테스트 및 안정성 (Testing & Stability)
- [ ] 단위 테스트(Unit Test)가 작성되었고 모두 통과하는가?
- [ ] 회귀(Regression) 위험을 최소화했는가?

### 4. 보안 및 성능 (Security & Performance)
- [ ] 하드코딩된 비밀번호나 민감한 정보가 없는가?
- [ ] 불필요한 리소스 낭비나 성능 저하 요소가 없는가?

### 5. 문서화 (Documentation)
- [ ] 코드 변경에 맞춰 관련 문서(README, API Docs 등)가 업데이트되었는가?

## 🚫 반려 (Reject) 사유
다음 중 하나라도 해당되면 PR은 반려되며 수정 후 다시 리뷰를 받아야 합니다:
- 단위 테스트 실패
- 민감한 정보(Secret Key 등) 노출
- Issue 요구사항 미충족
