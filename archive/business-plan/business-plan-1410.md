---
id: business-plan-1410
domain: business-plan
claim: AI로 가격 비교나 견적 계산 기능을 만드는 사업자는 화면에 오류가 없다고 안심하지 말고, 공개하기 전에 가장 싼 값과 가장 비싼 값을
  직접 넣어 결과가 말이 되는지 확인해야 합니다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://eopla.net/magazines/51140
  author: Macultist (Web 개발자)
  seen: '2026-12-31'
  quote: 5,784개 가운데 323개에서 최고가를 내도 저렴하다고 나오고 있었습니다.
  source: 이오플래닛 매거진
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI개발
- 테스트
- 가격비교
- MVP
- 출시점검
---
동물병원비 비교 사이트를 만든 한 개발자는 공개하고 열흘쯤 지나, 동네 최고가를 넣어도 "저렴한 편"이라고 나오는 문제를 발견했습니다. 중간값 이하면 저렴하다고 안내하게 했는데, 중간값과 최고가가 같은 지역이 있었기 때문입니다. 전체를 세어 보니 지역과 항목을 짝지은 5,784개 가운데 323개에서 같은 문제가 있었습니다. 오류 표시가 없어 숫자를 직접 넣어 보지 않으면 알기 어려운 문제였습니다. 계산 기능을 만들면 최저값과 최고값, 조사 범위를 벗어난 값부터 넣어 보고, 한 곳에서 틀리면 전체 데이터에서 같은 문제가 몇 건인지 세어 보세요.
