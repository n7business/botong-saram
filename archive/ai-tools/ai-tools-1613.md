---
id: ai-tools-1613
domain: ai-tools
claim: '클로드 코드에 로그인한 뒤 ''API Error: 403 Request not allowed''가 뜨면 재설치하지 말고, 구독이 살아
  있는지부터 claude.ai 설정에서 확인해야 한다.'
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: verify your subscription is active at [claude.ai/settings](https://claude.ai/settings)
  source: Claude Code 공식 문서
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
- 로그인
- 구독
- 오류해결
verified_by: 공식 출처
---
이 오류는 로그인은 됐지만 요청이 허용되지 않을 때 나옵니다. Pro·Max·Ultra 구독자라면 claude.ai/settings에서 구독이 활성 상태인지 먼저 확인하세요. API 종량제인 Console 계정이라면 관리자가 'Claude Code' 또는 'Developer' 역할을 줬는지 Console의 Members 페이지에서 확인해야 합니다. 회사 프록시를 거치는 인터넷이라면 프록시가 요청을 막고 있을 수도 있습니다. 원인이 분명하지 않으면 /logout으로 로그아웃하고 클로드 코드를 껐다 켠 뒤 다시 로그인해 보세요.
