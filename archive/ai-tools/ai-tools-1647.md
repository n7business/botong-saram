---
id: ai-tools-1647
domain: ai-tools
claim: 내 컴퓨터에서 돌릴 AI 모델은 파라미터 수가 크다고 고르지 말고, 후보 모델에 같은 일을 맡겨 결과를 비교한 뒤 골라야 한다.
status: verified
evidence: observed
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4134/
  author: 조훈(Hoon Jo)
  seen: '2027-01-01'
  quote: “몇 B인가”보다 “어떤 모델인가”에 따라 결과가 더 크게 달라졌습니다.
  source: 요즘IT
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 로컬AI
- 모델선택
- 오픈웨이트
- 비교
verified_by: 실무자 실측(단일 출처)
---
서버 장애 10개를 맡긴 실험에서 가장 큰 80B급 모델은 1점 만점에 0.493점이었고, 27B 모델은 0.893점으로 오픈 웨이트 모델 중 1위였습니다. 크기가 비슷한 30B급끼리도 점수가 크게 갈렸습니다. 반대로 같은 계열에서 31B를 12B로 줄이면 쉬운 문제부터 점수가 떨어졌으므로 너무 작은 모델도 조심해야 합니다. 자주 하는 업무 몇 가지를 정해 후보 모델에 똑같이 시켜 보고 고르세요. 이 결과는 서버 운영 업무에 한정된 것이라 문서 작성이나 상담에서는 순위가 다를 수 있습니다.
