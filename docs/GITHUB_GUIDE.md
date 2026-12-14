# GitHub 팀 실습 가이드

팀장은 Collaborator를 초대하고 팀원은 동일 원격 저장소를 clone한다. 별도 저장소나 fork는 사용하지 않는다.

```bash
git clone https://github.com/kmkor122323-hub/Haness.git
cd Haness
git remote -v
git fetch origin
git switch frontend
git pull --ff-only origin frontend
git switch -c feature/frontend-login-ui
# 작업 후
git status
git diff
git add <변경파일>
git diff --cached
git commit -m "feat: 로그인 화면 UI 구현"
git push -u origin feature/frontend-login-ui
```
기존 작업 브랜치 재개 시 해당 브랜치로 이동하고 같은 이름의 origin 브랜치를 pull한다. 아직 push하지 않은 브랜치는 원격 브랜치가 없다. pull 전 변경 상태를 확인한다. 충돌 발생 시 원인을 확인하고 팀원과 협의하여 해결 후 테스트한다.

PR: base=frontend, compare=feature/frontend-login-ui. 리뷰 후 병합. 이후 frontend → develop, develop → main 순서로 PR한다. Issue로 작업을 등록하고 Projects 사용 시 Todo → In Progress → Review → Done으로 관리한다.

비밀번호, API 키, DB 접속 정보, 개인키 및 .env는 커밋하지 않는다. 공개 저장소이므로 특히 주의한다. GitHub Pages는 정적 사이트용이며 백엔드 서버를 실행하지 않는다. CI/CD는 MVP 이후 도입하며 PR 빌드/테스트부터 검증하고 배포는 수동 검증 후 설정한다. Secrets를 사용하고 최소 권한 및 SSH 호스트 검증을 적용한다.
