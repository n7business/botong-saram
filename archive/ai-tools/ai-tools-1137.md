---
id: ai-tools-1137
domain: ai-tools
claim: AI가 만든 쇼핑몰·주문 계산 코드에서 배송비 같은 주문당 1회 비용은 상품을 여러 개 담은 주문으로 직접 시험해, 상품마다 배송비가
  중복으로 붙지 않는지 확인해야 한다.
status: candidate
evidence: consensus
confidence: 0.75
sources:
- url: https://www.youtube.com/watch?v=KGFieLeRa_8
  author: 양실장 (양실장의 바이브코딩대학)
  seen: '2026-12-10'
  quote: 반복이 끝난 뒤 한 번만 더 한다라고 하는 겁니다.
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
- 쇼핑몰
- 배송비
- 자바스크립트
---
주문 합계를 구하는 코드가 상품을 하나씩 더하는 반복 안에서 배송비까지 함께 더하면, 상품 수만큼 배송비가 붙는다. 예를 들어 3만 원 미만이면 배송비 3,000원인 규칙에서 12,000원과 8,000원 상품을 함께 주문하면 23,000원이 맞다. 그런데 반복 안에서 배송비를 더하면 26,000원이 나온다. 반복 안에서는 상품 가격만 더하고, 배송비는 반복이 끝난 뒤 한 번만 더해야 한다. 상품 한 개짜리 주문으로만 시험하면 이 오류가 드러나지 않으니 여러 개를 담은 주문으로 꼭 확인해야 한다.
