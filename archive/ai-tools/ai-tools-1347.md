---
id: ai-tools-1347
domain: ai-tools
claim: AI 판정기나 프롬프트를 고치기 전에는 고치지 않은 상태의 점수(기준선)를 같은 평가셋으로 세 번쯤 재서 점수가 저절로 얼마나 흔들리는지
  알아 두고, 고친 결과가 그 범위를 넘을 때만 개선으로 봐야 한다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.gpters.org/ai-agent/post/infinitary-사용기-llm-평가-개선을-에이전트에게-두-가지-스킬로-맡겨보기-mxog5mnn
  author: 아그나르
  seen: '2026-12-16'
  quote: 기준선을 세 번 재서 흔들림 폭을 잡았어요.
  source: 지피터스 GPTers
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 평가셋
- LLM판정
- 기준선
- 프롬프트개선
verified_by: 실무자 실측(단일 출처)
---
AI는 같은 입력에도 매번 조금씩 다른 답을 내므로, 한 번 잰 점수끼리 비교하면 우연히 오른 것을 개선으로 착각할 수 있습니다. 고정한 평가셋으로 기준선을 세 번 재면 흔들림 폭을 알 수 있습니다. 사례에서는 기준선이 56~57명이었고, 첫 수정안은 56명이 나와 개선이 아니라고 판단해 되돌렸습니다. 평가 비용(사례에서는 세 번에 7.20달러)도 미리 계산해 두세요.
