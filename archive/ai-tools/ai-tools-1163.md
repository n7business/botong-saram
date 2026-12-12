---
id: ai-tools-1163
domain: ai-tools
claim: AI에게 기존 프로그램이나 업무 방식을 새로 옮기게 할 때는 '모르면 추측하지 말고 기존 것이 하던 그대로 옮기라'는 규칙을 주고, 이미
  옮긴 부분도 그 규칙에 비춰 다시 점검시켜야 한다.
status: merged
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-11'
  quote: an engineer made it a rule to port exactly what Python did.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI코딩
- 시스템교체
- AI규칙
- 추측금지
merged_into: ai-tools-1011
---
AI는 기존 동작을 정확히 모르면 그럴듯하게 짐작해 채워 넣는다. Anthropic에서는 AI가 기존 동작을 짐작한 사례가 나오자 엔지니어가 '기존 것이 하던 그대로 옮긴다'를 규칙으로 정했다. 그 뒤 AI가 기존 코드를 이 규칙과 대조해 짐작에 기댄 곳을 7곳 더 찾아냈다. 규칙을 만든 뒤에는 앞으로 할 작업에만 적용하지 말고, 이미 끝난 작업도 그 규칙으로 다시 훑게 해야 한다.
