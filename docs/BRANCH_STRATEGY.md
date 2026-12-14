# 브랜치 전략

main: 안정적인 배포본, 직접 push 금지. develop: 개발 통합. frontend/backend/ai/physical: develop에서 분기한 파트 통합 브랜치.

작업 브랜치는 담당 파트의 최신 상태에서 분기한다. 이름은 소문자와 하이픈을 사용하며 feature/frontend-login-ui, fix/backend-login-error, docs/readme-update 등을 사용한다. frontend와 frontend/login-ui는 동시에 존재할 수 없으므로 금지한다.

병합: 작업 → 담당 파트 → develop → main. 공통 문서 작업은 develop에서 분기하여 develop으로 PR한다. 모든 병합은 리뷰와 검증 후 진행한다. 파트 간 공통 변경은 develop에서 통합 후 각 파트에 반영한다. 공유 브랜치 force push 금지. 긴급 수정은 main에서 hotfix/* 분기 후 PR하고 develop에도 반영한다.

팀장 초기 구성(기존 브랜치는 재생성하지 않음):
```bash
git switch main
git pull --ff-only origin main
git switch -c develop
git push -u origin develop
# 각 파트에 대해 반복
git switch develop
git switch -c frontend
git push -u origin frontend
```
