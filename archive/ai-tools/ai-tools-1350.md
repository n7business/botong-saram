---
id: ai-tools-1350
domain: ai-tools
claim: AI 에이전트 앱에서 작업자 모델이나 규칙을 바꿨는데 반영되지 않는다면, 설정 화면보다 앞서 적용되는 저장된 지침이 있는지부터 확인해
  그 문장을 고치거나 지워야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://www.gpters.org/ai-agent/post/infinitary-사용기-llm-평가-개선을-에이전트에게-두-가지-스킬로-맡겨보기-mxog5mnn
  author: 아그나르
  seen: '2026-12-16'
  quote: 저장한 지침이 설정 화면보다 앞선 적이 있어요.
  source: 지피터스 GPTers
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 멀티에이전트
- 지침
- 모델변경
- Infinitary
---
에이전트에 저장해 둔 지침이 설정 화면의 선택보다 우선 적용될 수 있습니다. 사례에서는 설정에서 작업자 모델을 GPT-6.3 Astra로 골랐는데도 '작업자는 계속 Claude Opus 5.5를 쓴다'는 저장 지침 때문에 Opus가 붙었습니다. 지금 도는 작업은 직접 바꾸고, 다음 작업에도 같은 일이 생기지 않도록 지침 문장을 지워야 합니다. 모델이나 규칙을 바꿀 때는 저장된 지침부터 확인하세요.
