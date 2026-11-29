---
id: ai-tools-0889
domain: ai-tools
claim: AI에게 '수익률 더 잘 나오게 개선해 줘'라고 하기 전에는 손대지 않을 검증 기간을 먼저 정하고, 그 기간 데이터를 코드에서 아예 쓰지
  못하게 막아야 한다. 막지 않으면 AI가 전체 기간으로 값을 고른 뒤 같은 기간의 성적을 결과로 내놓는다.
status: verified
evidence: observed
confidence: 0.7
sources:
- url: https://www.gpters.org/vibe-coding/post/같은-ai에-말-한-줄만-바꿨더니-백테스트가-576-20-claude-code로-백테스트-207개를-짜게-해-mx09r9qj
  author: colkit
  seen: '2026-11-29'
  quote: '"개선해 줘"를 하기 전에 손대지 않을 기간을 먼저 정하고, 그 기간은 코드에서 아예 못 쓰게 막습니다.'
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
- 백테스트
- 과최적화
- Claude Code
- 검증
verified_by: 실무자 실측(단일 출처)
---
화자 실험에서 '개선해 줘'를 한 번 요청하자 90개 중 24~31개가 전체 기간 데이터로 설정값을 고르고, 같은 기간의 성적을 결과로 냈습니다. 시험지를 미리 보고 푼 점수와 같습니다. 모델마다 차이가 커서 Opus는 30개 중 19개, Haiku는 11개, Sonnet은 1개였습니다. 확인용 기간은 지시문으로만 정하지 말고 코드에서 접근할 수 없게 막아야 합니다.
