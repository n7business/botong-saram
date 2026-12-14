---
id: ai-tools-1294
domain: ai-tools
claim: 클로드 코드 v2.1.347부터는 /logout을 하면 최근 쓴 MCP 서버 로그인도 해제를 요청하고, 일부 서버는 다른 컴퓨터에서도
  로그아웃시키므로, 여러 컴퓨터에서 같은 연결 도구를 쓴다면 로그아웃 뒤 다른 컴퓨터의 연결도 다시 확인해야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-15'
  quote: Changed `/logout` and `claude auth logout` to ask MCP servers to revoke recently
    used logins where possible; some servers also sign you out on your other computers
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- mcp
- logout
- 2.1.347
verified_by: 공식 출처
---
v2.1.347부터 /logout과 claude auth logout은 클로드 코드에서만 로그아웃하는 데서 그치지 않습니다. 최근 쓴 MCP 서버의 로그인도 가능한 한 해제해 달라고 요청합니다. 서버에 따라서는 다른 컴퓨터에 있는 같은 계정 로그인까지 함께 끊깁니다. 예를 들어 사무실 컴퓨터에서 로그아웃했는데 집 컴퓨터의 예약 작업이 연결 도구에 들어가지 못하게 될 수 있습니다. 해제하지 못한 서버가 있으면 경고에 그 이름이 나오니 확인해 두세요.
