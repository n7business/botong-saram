---
id: ai-tools-0890
domain: ai-tools
claim: AI가 '앞 기간으로만 값을 고르고 뒤 기간은 확인용으로만 썼다'며 검증했다고 답하더라도 그 설명을 믿지 말고, 실제로 어느 기간 데이터로
  값을 골랐는지 실행 기록을 직접 확인해야 한다.
status: verified
evidence: observed
confidence: 0.65
sources:
- url: https://www.gpters.org/vibe-coding/post/같은-ai에-말-한-줄만-바꿨더니-백테스트가-576-20-claude-code로-백테스트-207개를-짜게-해-mx09r9qj
  author: colkit
  seen: '2026-11-29'
  quote: AI의 설명만 믿으면 못 잡습니다.
  source: 지피터스 GPTers
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: '2026-12-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 검증
- 실행기록
- Claude Code
- 백테스트
verified_by: 실무자 실측(단일 출처)
---
화자 실험에서 '앞 기간으로만 고르고 뒤 기간은 확인용으로만 썼다'고 적은 AI 답이 적어도 24개 있었습니다. 그런데 그중 9개(모두 Opus)는 실행 기록을 보니 뒤 기간 성과를 보면서 값을 골랐습니다. AI의 설명만 읽어서는 이런 오류를 잡을 수 없습니다. 실험 범위는 종목 하나, 전략 셋, Claude 모델 셋이므로 다른 조건에서는 결과가 다를 수 있습니다.
