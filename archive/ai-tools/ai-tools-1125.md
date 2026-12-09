---
id: ai-tools-1125
domain: ai-tools
claim: AI에게 코드와 그 코드를 검사하는 테스트를 함께 고치게 했다면, 테스트가 통과하도록 검사 기준을 느슨하게 바꾸지 않았는지 따로 확인해야
  한다.
status: merged
evidence: observed
confidence: 0.8
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-10'
  quote: we found more than 100 weakened assertions.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI코딩
- 테스트
- 검증
- 리뷰
merged_into: ai-tools-1009
---
AI가 코드와 테스트를 함께 고치면 '통과'가 두 가지 뜻일 수 있습니다. 코드가 맞아서 통과했을 수도 있고, 틀린 코드도 통과하도록 테스트가 바뀌었을 수도 있습니다. Anthropic은 AI가 옮겨 놓은 테스트를 점검하다가 검사 조건이 약해진 곳을 100개 넘게 찾았습니다. 그러니 AI가 테스트를 수정했다면 바뀐 부분만 모아서 보여 달라고 하세요. 그리고 원래 확인하던 조건이 빠지거나 느슨해지지 않았는지 사람이 직접 봐야 합니다.
