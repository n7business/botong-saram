---
id: ai-tools-1209
domain: ai-tools
claim: 파세오처럼 여러 AI 세션을 관리하는 앱에서 지휘용 AI가 새 세션을 띄우게 한다면, 띄우자마자 하위 세션에서 떼어 독립시키게 해야 한다.
  지휘용 세션을 보관하는 순간 그 아래 세션도 함께 사라진다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/ax-education/post/마케팅-ax-세션이-20개-돌아가도-오른팔이랑만-대화해요-파세오-오케스트레이션-에이전트-제작기-mxhbnria
  author: 지피터스_강지인
  seen: '2026-12-10'
  quote: 파세오는 세션을 보관하면 그 아래 하위 세션도 같이 보관해요.
  source: 지피터스 GPTers
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 파세오
- 오케스트레이션
- 세션관리
- Paseo
---
파세오는 세션을 보관하면 그 아래에 딸린 하위 세션도 같이 보관합니다. 지휘용 AI가 교대하면서 새 지휘 세션을 자기 하위로 띄운 뒤 자신을 보관했더니, 새 세션이 생긴 지 54초 만에 함께 사라졌습니다. 나중에 확인해 보니 다른 작업 세션 13개도 같은 구조로 딸려 있었습니다. 지침에 '세션을 만들면 바로 떼서 네 하위에 두지 마'라고 적어 두어야 합니다. 교대할지는 AI가 스스로 정하지 않고 '교대 필요'라고만 알리게 해서, 사람이 정하거나 정해진 시각의 예약으로 처리하는 편이 안전합니다.
