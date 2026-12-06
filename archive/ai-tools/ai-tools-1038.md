---
id: ai-tools-1038
domain: ai-tools
claim: 클로드 에이전트 SDK로 만든 AI 에이전트를 고객에게 상품으로 제공한다면 클로드 구독(claude.ai) 로그인을 붙이지 말고 API
  키 인증으로 연결해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/agent-sdk/overview
  author: Anthropic
  seen: '2026-12-07'
  quote: Use the API key authentication methods described in the Quickstart instead.
  source: Claude Code 공식 문서
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: '2027-01-06'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- agent-sdk
- api-key
- 이용약관
- 에이전트상품화
verified_by: 공식 출처
---
Anthropic은 사전 승인 없이 외부 개발자가 자기 제품에서 claude.ai 로그인이나 구독 사용 한도를 쓰게 하는 것을 허용하지 않는다. 에이전트 SDK로 만든 에이전트도 여기에 포함된다. 고객용 챗봇이나 업무 자동화 에이전트를 만들어 팔거나 제공하려면 처음부터 API 키 방식으로 설계하고, 사용량에 따른 API 요금을 원가에 넣어야 한다. 이런 제품에는 Anthropic 상용 이용약관이 적용된다는 점도 확인해 두어야 한다.
