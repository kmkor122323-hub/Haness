# Haness

웹·AI·피지컬 통합 서비스 팀 프로젝트입니다.

초기 MVP는 만족도 버튼 장비 1종과 웹·백엔드·AI 연동을 대상으로 합니다. 세부 기술 스택과 실행 방법은 구현 후 확정합니다.

## 프로젝트 구조

- frontend/: 화면
- backend/: 서버 및 API
- ai/: AI 기능
- physical/: 장치 연동
- docs/: 설계 및 협업 문서

## 협업 문서

- [팀 협업 안내](CONTRIBUTING.md)
- [브랜치 전략](docs/BRANCH_STRATEGY.md)
- [커밋 규칙](docs/COMMIT_CONVENTION.md)
- [GitHub 실습 가이드](docs/GITHUB_GUIDE.md)
- [아키텍처](docs/ARCHITECTURE.md)
- [안전 검토](docs/SAFETY.md)

main 직접 push 금지. 작업 → 파트 → develop → main 순서로 PR을 진행합니다. 공통 문서는 develop으로 PR합니다.

현재는 초기 문서 및 폴더 구성 단계이며 기능 구현 및 CI/CD는 포함되지 않습니다.
