---
id: ai-tools-1164
domain: ai-tools
claim: AI 작업물에 남긴 검토 지적이 쌓였다면 AI에게 지난 지적을 한꺼번에 읽혀 반복되는 문제를 묶고 규칙안을 내게 한 뒤, 사람이 고치고
  승인한 규칙만 CLAUDE.md 같은 규칙 파일에 넣어야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-11'
  quote: an agent also went through about 60 of the team’s review comments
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
- CLAUDE.md
- AI규칙
- 검토
- 재발방지
---
지적 하나하나를 그때그때 규칙으로 만들면 빠지는 것이 생긴다. Anthropic은 팀이 남긴 검토 지적 약 60건을 AI에게 훑게 해 반복되는 문제를 묶고 규칙을 제안하게 했다. 엔지니어가 그 규칙안을 고치고 승인한 뒤에 CLAUDE.md에 넣었다. AI가 낸 규칙안을 그대로 넣지 말고 사람이 최종 확인해야 한다.
