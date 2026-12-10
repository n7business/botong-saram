---
id: growth-0870
domain: growth
claim: 카드사 심사 전에는 dev·test 주소가 아닌 실제 서비스 주소에 테스트 키로 결제창을 붙여 두고, 회원만 결제할 수 있는 서비스라면
  심사용 테스트 계정을 주고 심사가 끝날 때까지 유지해야 한다고 라드랩은 전한다.
status: candidate
evidence: consensus
confidence: 0.65
sources:
- url: https://disquiet.io/products/32fd3a12-061a-47c3-b893-ca0cd0e49745
  author: 라드랩
  seen: '2026-12-11'
  quote: dev나 test 주소가 아니라 실제 주소여야 합니다.
  source: 디스콰이엇
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- PG심사
- 카드결제
- 테스트계정
- 토스페이먼츠
---
심사하는 사람이 실제 주소로 들어가 결제창까지 직접 가 볼 수 있어야 합니다. 계약 전이라도 테스트 키로 결제창을 붙여 둘 수 있으니, 개발용이나 테스트용 주소가 아닌 실제 운영 주소에 붙여 두세요. 로그인한 회원만 결제할 수 있는 구조라면 심사용 테스트 계정을 만들어 전달하고, 심사가 끝나기 전에 그 계정을 지우거나 막으면 안 됩니다.
