---
id: ai-tools-1332
domain: ai-tools
claim: 클로드 코드 v2.1.347 이하에서는 직접 멈춘 백그라운드 작업이 앱을 다시 켜거나 세션을 다시 열 때 저절로 다시 돌 수 있으므로,
  백그라운드 작업을 쓴다면 v2.1.348 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-16'
  quote: Fixed Claude restarting a background command, agent, monitor or MCP call
    that you had stopped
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
- 백그라운드
- 업데이트
- v2.1.348
verified_by: 공식 출처
---
클로드 코드에서 백그라운드로 돌리던 명령, 에이전트, 모니터, MCP 호출을 직접 멈췄더라도, 이전 버전에서는 앱을 다시 켜거나 세션을 다시 열면 그 작업이 다시 시작될 수 있었습니다. 발송이나 파일 수정처럼 다시 돌면 곤란한 작업이라면 문제가 됩니다. v2.1.348에서 고쳐졌으니 백그라운드 작업을 자주 쓴다면 먼저 업데이트하세요. 업데이트 전에 세션을 다시 열었다면 멈춘 작업이 다시 돌고 있지 않은지 /tasks에서 확인하세요.
