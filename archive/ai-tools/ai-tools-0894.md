---
id: ai-tools-0894
domain: ai-tools
claim: 고객 자료가 오가는 시스템을 AI로 바꾸면서 결과를 비교할 때는 고객 원문을 열어 보거나 기록하지 말고, 어디서 얼마나 달라졌는지 같은
  차이의 모양만 기록해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-30'
  quote: we recorded the shape of each difference
  source: Anthropic Engineering 블로그
first_seen: '2026-11-30'
last_confirmed: '2026-11-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 개인정보
- 로그
- 시스템이전
- 비교검증
---
기존 시스템과 새 시스템이 어디서 다른지 알려고 고객 원문이나 AI 답변을 통째로 로그에 남기면 개인정보가 쌓입니다. 내용 대신 몇 번째 단계에서, 몇 번째 글자부터, 길이가 얼마나 달랐는지만 남기세요. 그래도 문제 위치를 찾을 수 있습니다. 같은 문제는 대체로 같은 모양을 남기므로 모양별로 묶어서 고치면 됩니다. Anthropic은 고객 요청을 읽지 않고도 이 방식으로 차이를 찾아냈습니다.
