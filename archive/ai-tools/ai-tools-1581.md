---
id: ai-tools-1581
domain: ai-tools
claim: claude.ai에서 연결한 커넥터가 클로드 코드의 /mcp 목록에 보이지 않으면 다시 연결하기 전에, /status로 API 키가 아니라
  claude.ai 구독 계정으로 로그인돼 있는지 확인해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/mcp
  author: Anthropic
  seen: '2026-12-31'
  quote: run `/status` to confirm which authentication method is active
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
- API키
- 문제해결
verified_by: 공식 출처
---
claude.ai에서 추가한 커넥터는 클로드 코드가 claude.ai 구독 로그인을 쓰고 있을 때만 불러옵니다. 예전에 /login을 했더라도 컴퓨터에 ANTHROPIC_API_KEY 같은 환경변수나 apiKeyHelper 설정이 살아 있으면 커넥터가 나오지 않습니다. 먼저 /status를 실행해 지금 어떤 로그인 방식이 쓰이는지 보세요. API 키가 잡혀 있다면 그 환경변수나 설정을 해제한 뒤 /login으로 claude.ai 계정을 고르면 됩니다. 로그인 방식이 맞는데도 안 보이면 일시적인 네트워크 문제일 수 있으니 클로드 코드를 다시 시작해 보세요. API 키를 다른 프로그램에서도 쓰고 있다면 지우기 전에 그 프로그램에 영향이 없는지 확인해야 합니다.
