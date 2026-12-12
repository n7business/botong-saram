---
id: ai-tools-1262
domain: ai-tools
claim: AI가 1분 만에 만든 엑셀 집계표는 그대로 보고에 쓰지 말고, 같은 데이터를 구글 시트나 엑셀 피벗으로 한 번 더 집계해 숫자가 맞는지
  맞춰 봐야 한다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.youtube.com/watch?v=CUZkOXG6LBo
  author: 라핀
  seen: '2026-12-13'
  quote: 보고서엔 제 이름이 올라갑니다.
  source: 직장인 AI 업무 자동화 | 라핀
first_seen: '2026-12-13'
last_confirmed: '2026-12-13'
review_by: '2027-01-12'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 엑셀
- 집계
- 교차검증
- 피벗
- 클로드
verified_by: 실무자 실측(단일 출처)
---
같은 주문 엑셀을 넣었는데 클로드는 168건, 직접 만든 피벗은 198건으로 30건이 달랐다. 원인은 계산 실수가 아니었다. 무엇을 1건으로 세는지가 서로 달랐다. 클로드는 주문 번호를 셌고, 피벗은 상품 줄을 셌다. 보고서에는 내 이름이 올라가므로 AI가 낸 숫자는 피벗 같은 다른 방법으로 최소 한 번은 확인한다. 두 숫자가 다르면 어느 쪽이 틀렸는지보다 집계 기준이 어떻게 다른지를 먼저 찾는다.
