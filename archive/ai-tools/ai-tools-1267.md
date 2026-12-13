---
id: ai-tools-1267
domain: ai-tools
claim: AI로 옛 엑셀·프로그램을 새것으로 옮기게 할 때는 '옛것이 하던 그대로 옮기고, 모르는 동작은 추측하지 말라'는 규칙을 처음부터 줘야
  한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-14'
  quote: an engineer made it a rule to port exactly what Python did.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마이그레이션
- 규칙
- CLAUDE.md
- 추측금지
---
AI는 옛 프로그램의 동작이 확실하지 않으면 그럴듯하게 추측해서 채워 넣을 수 있습니다. Anthropic은 에이전트 하나가 추측으로 옮긴 부분을 발견한 뒤 '파이썬이 하던 그대로 옮긴다'를 규칙으로 정했습니다. 그다음 에이전트에게 기존 코드를 이 규칙과 대조하게 했더니, 추측에 기댄 곳 7군데가 더 나왔습니다. 옮기는 작업을 맡기기 전에 이 규칙을 지시문이나 CLAUDE.md에 넣어 두고, 이미 옮긴 결과도 이 규칙에 맞는지 다시 점검하게 하면 좋습니다.
