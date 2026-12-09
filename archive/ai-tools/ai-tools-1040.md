---
id: ai-tools-1040
domain: ai-tools
claim: 웹이나 모바일 앱에서 시작한 클로드 코드 작업을 터미널로 가져오는 'claude --teleport'와, 터미널 세션을 데스크톱 앱으로
  넘기는 '/desktop'은 claude.ai 구독이 있어야 쓸 수 있으므로 API 키만으로 쓰는 경우에는 이 흐름을 계획에 넣으면 안 된다.
status: merged
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-07'
  quote: Teleport requires a claude.ai subscription.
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
- claude-code
- teleport
- 구독
- 세션이동
verified_by: 공식 출처
merged_into: ai-tools-1135
---
클로드 코드는 세션을 웹·모바일·터미널·데스크톱 사이로 옮길 수 있다. 다만 'claude --teleport'와 '/desktop' 명령은 claude.ai 구독이 있어야 동작한다. '/desktop'은 지원되는 플랫폼에서만 쓸 수 있다. API 키로만 클로드 코드를 쓰고 있다면 '밖에서 시작하고 사무실에서 이어 받기' 같은 작업 방식을 짜기 전에 구독이 필요한지 먼저 확인해야 한다.
