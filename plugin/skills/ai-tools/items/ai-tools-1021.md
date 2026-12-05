# 클로드 코드 플러그인이 깃허브에 공개돼 있다면 터미널에서 '/plugin install' 뒤에 저장소 주소(owner/repo, https://, git@ 형식)를 붙여 넣기만 해도 바로 설치해 쓸 수 있다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.337부터 터미널의 /plugin install 명령이 git 주소를 바로 받는다. 'owner/repo'나 https 주소를 붙여 넣으면 플러그인이 설치되고, 설치 즉시 쓸 수 있다. 다른 터미널이나 시작 훅에서 설치한 플러그인도 이제 열려 있는 세션이 /reload-plugins 없이 불러온다. 다만 회사(조직) 관리자가 막아 둔 플러그인은 설치 옵션이 거부된다. 처음 보는 저장소라면 설치 전에 그 플러그인이 무슨 일을 하는지 먼저 읽어 봐야 한다.

- 근거 policy · 처음 2026-12-06 · 최근 확인 2026-12-06 · 재검토 2027-01-05 · 검증 공식 출처

## 출처
- anthropics · 2026-12-06 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away
