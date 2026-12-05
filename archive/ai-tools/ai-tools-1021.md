---
id: ai-tools-1021
domain: ai-tools
claim: 클로드 코드 플러그인이 깃허브에 공개돼 있다면 터미널에서 '/plugin install' 뒤에 저장소 주소(owner/repo, https://,
  git@ 형식)를 붙여 넣기만 해도 바로 설치해 쓸 수 있다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-06'
  quote: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin
    and use it right away
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 플러그인
- 설치
verified_by: 공식 출처
---
2.1.337부터 터미널의 /plugin install 명령이 git 주소를 바로 받는다. 'owner/repo'나 https 주소를 붙여 넣으면 플러그인이 설치되고, 설치 즉시 쓸 수 있다. 다른 터미널이나 시작 훅에서 설치한 플러그인도 이제 열려 있는 세션이 /reload-plugins 없이 불러온다. 다만 회사(조직) 관리자가 막아 둔 플러그인은 설치 옵션이 거부된다. 처음 보는 저장소라면 설치 전에 그 플러그인이 무슨 일을 하는지 먼저 읽어 봐야 한다.
