---
id: factory-ax-0422
domain: factory-ax
claim: 선반 나사 가공에서 떨림이 생기거나 팁 부하가 큰 가공업체는, 날 전체가 닿는 G92 대신 비스듬히 들어가 한쪽 날만 닿게 깎는 G76을
  검토할 만하다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=dP7cpZphKPY
  author: Malco JACK — 베스트정공 대표
  seen: '2026-12-05'
  quote: G76은 비스듬히 들어가며 한쪽 날 포인트만 닿게 깎는다
  source: Malco JACK — 베스트정공 대표 (@MalcoJack)
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- CNC선반
- 나사가공
- G76
- G92
- 떨림
---
G92(수기로는 G32)는 날 전면이 닿으면서 깎기 때문에 부하가 크고 떨림이 생깁니다. 대신 프로그램이 간단해서 많이 씁니다. G76은 30도나 45도 같은 각도로 비스듬히 들어가 한쪽 날 포인트만 닿게 하므로 덜 떨리고, G코드 두 줄로 끝납니다. 다만 닿는 쪽 날만 닳습니다. 화자는 피치가 작으면 G92로 충분하고, 피치가 크고 나사가 길면 G76을 쓰는 편이 낫다고 봅니다. 시작 각도를 바꿔야 하는 두 줄 나사 같은 특수 나사에는 G32를 씁니다.
