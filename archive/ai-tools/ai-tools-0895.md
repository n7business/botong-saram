---
id: ai-tools-0895
domain: ai-tools
claim: AI 에이전트에게 오류 기록을 처리하게 할 때는 기록을 한 건씩 넘기지 말고, 같은 종류끼리 묶은 뒤 처음 보는 종류가 나왔을 때만 알려야
  한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-30'
  quote: alerted a coordinating Claude agent only when it saw a new kind of record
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
- AI에이전트
- 오류관리
- 토큰절약
---
오류 하나가 같은 기록을 수천에서 수십만 건 남길 수 있습니다. 이걸 한 건씩 AI에게 넘기면 시간과 토큰이 낭비되고 같은 문제를 여러 번 고치게 됩니다. 정해진 간격으로 기록을 종류별로 묶고, 새로운 종류가 나왔을 때만 에이전트에 알리세요. 한 종류는 한 에이전트가 맡게 하면 됩니다. Anthropic은 10~30분마다 이렇게 묶는 스크립트를 돌렸습니다.
