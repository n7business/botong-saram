---
id: ai-tools-1290
domain: ai-tools
claim: 클로드 코드 v2.1.347부터는 API 키나 Console 계정으로 로그인해도 /desktop과 claude --desktop으로 터미널
  세션을 클로드 데스크톱 앱으로 옮길 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-15'
  quote: Added `/desktop` and `claude --desktop` for people signed in with an API
    key or a Console account
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: ai-tools-1223
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- desktop
- api-key
- 2.1.347
verified_by: 공식 출처
---
예전에는 터미널 작업을 데스크톱 앱으로 넘기는 /desktop을 claude.ai 구독으로 로그인했을 때만 쓸 수 있었습니다. v2.1.347부터는 API 키나 Console 계정으로 로그인해도 /desktop과 claude --desktop을 쓸 수 있습니다. /desktop은 세션을 데스크톱 앱으로 복사하기 전에 먼저 묻습니다. 먼저 claude --version으로 버전을 확인하고, 낮으면 claude update로 올리세요. 웹 작업을 터미널로 가져오는 claude --teleport는 이번 변경 내용에 없으므로 따로 확인해야 합니다.
