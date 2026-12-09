---
id: ai-tools-1138
domain: ai-tools
claim: AI가 만든 프로그램에 '3만 원 이상 무료배송'·'60점 이상 합격' 같은 기준이 있다면, 기준값과 정확히 같은 값(30,000원,
  60점)을 넣어 결과가 맞는지 시험해야 한다.
status: candidate
evidence: consensus
confidence: 0.7
sources:
- url: https://www.youtube.com/watch?v=KGFieLeRa_8
  author: 양실장 (양실장의 바이브코딩대학)
  seen: '2026-12-10'
  quote: 19 > 19는 false이고 19 >= 19는 true다.
  source: 양실장의 바이브코딩대학 (@VibecodingUniversity)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 검증
- 경계값
- 가격규칙
---
'이상'은 >=, '초과'는 >로 써야 하는데, 이 둘을 헷갈리면 기준값과 정확히 같은 경우에만 결과가 틀린다. 예를 들어 60점 이상 합격을 '> 60'으로 쓰면 60점이 불합격으로 처리된다. 기준보다 훨씬 크거나 작은 값으로만 시험하면 이 오류를 놓친다. 가격 구간, 할인 조건, 무료배송 기준처럼 돈이 걸린 규칙은 기준값 바로 그 숫자로 꼭 확인해야 한다.
