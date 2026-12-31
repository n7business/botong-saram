---
id: ai-tools-1582
domain: ai-tools
claim: 클로드 코드의 /mcp에서 커넥터가 'session token rejected'로 나오면 커넥터 권한을 다시 승인하지 말고, /login으로
  클로드 코드에 다시 로그인한 뒤 커넥터를 재연결해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/mcp
  author: Anthropic
  seen: '2026-12-31'
  quote: Authorizing the connector again doesn't clear this state
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 커넥터
- 로그인
- 문제해결
verified_by: 공식 출처
---
이 표시는 지메일이나 노션 같은 서비스의 연결이 끊겼다는 뜻이 아닙니다. 클로드 코드의 로그인 정보를 claude.ai가 거부했다는 뜻입니다. 그래서 claude.ai에서 커넥터 권한을 다시 승인해도 상태가 풀리지 않습니다. 먼저 클로드 코드에서 /login을 실행해 다시 로그인하세요. 그다음 /mcp를 열어 해당 커넥터를 다시 연결하면 됩니다.
