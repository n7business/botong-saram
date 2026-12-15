---
id: ai-tools-1336
domain: ai-tools
claim: 클로드 코드 사용 중 GitHub CLI(gh) 로그인이 자꾸 풀린다면 클로드 코드를 v2.1.348 이상으로 업데이트해야 한다. 토큰을
  갱신하는 도중에 gh 호출이 중단되면서 로그아웃되던 문제가 이 버전에서 고쳐졌다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-16'
  quote: Fixed Claude Code signing you out of the GitHub CLI (`gh` 2.103+) by stopping
    a `gh` call while it renewed your token
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- github
- 로그인
- v2.1.348
verified_by: 공식 출처
---
이전 버전에서는 GitHub CLI(gh 2.103 이상)가 로그인 토큰을 갱신하는 도중에 클로드 코드가 gh 호출을 중단하면 GitHub 로그인이 풀릴 수 있었습니다. v2.1.348로 업데이트하면 고쳐집니다. 리눅스에서 CLAUDE_CODE_SUBPROCESS_ENV_SCRUB 설정을 켜 두었다면 gh도 2.104 이상으로 함께 올려야 합니다. 업데이트 전까지는 push나 PR 작업 전에 gh auth status로 로그인 상태를 확인하세요.
