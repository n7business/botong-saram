---
id: ai-tools-1621
domain: ai-tools
claim: 클로드 코드에 지메일·구글 캘린더·마이크로소프트 365를 연결할 때 'doesn't support local OAuth' 오류가 나면
  claude mcp add로 넣은 항목을 지우고 claude.ai의 커넥터 페이지에서 연결해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/mcp
  author: Anthropic
  seen: '2027-01-01'
  quote: don't support local OAuth from Claude Code
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 커넥터
- 지메일
- MCP
- 오류해결
verified_by: 공식 출처
---
지메일, 구글 캘린더, 마이크로소프트 365처럼 Anthropic이 직접 운영하는 일부 커넥터는 클로드 코드 안에서 바로 로그인할 수 없습니다. claude mcp add로 주소를 넣고 로그인을 반복해도 해결되지 않습니다. 먼저 claude mcp remove 뒤에 등록한 이름을 붙여 실행해 그 항목을 지우세요. 그다음 claude.ai/customize/connectors에서 서비스를 연결하면 클로드 코드에도 자동으로 나타납니다. 클로드 코드에 API 키가 아니라 claude.ai 구독 계정으로 로그인돼 있어야 합니다.
