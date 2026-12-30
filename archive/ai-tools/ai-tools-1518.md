---
id: ai-tools-1518
domain: ai-tools
claim: 쓰고 있는 예약·주문 프로그램을 AI로 새로 만들어 바꿀 때는 테스트 통과율만 믿지 말고, 실제로 들어오는 건을 기존 프로그램과 새 프로그램에
  함께 넣어 결과를 비교한 뒤 교체해야 한다.
status: verified
evidence: observed
confidence: 0.8
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic
  seen: '2026-12-30'
  quote: Our Rust API passed about 98% of its tests in April, yet only about a quarter
    of inputs matched on production traffic
  source: Anthropic Engineering 블로그
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI 코딩
- 시스템 교체
- 검증
- 병행 운영
verified_by: 실무자 실측(단일 출처)
---
앤트로픽이 자사 API를 다른 언어로 옮길 때 새 버전은 테스트를 약 98% 통과했지만, 실제 요청에서 모델에 보낼 입력이 기존과 일치한 비율은 4분의 1 정도였습니다. 테스트에 없던 경우가 실제 요청에는 있었고, 흔한 오류 하나가 여러 건에서 반복해 나타났기 때문입니다. 작은 예약·주문 프로그램을 바꿀 때도 기존 것을 바로 끄지 말고, 한동안 같은 건을 양쪽에 넣어 금액·날짜·상태가 같은지 대조하세요. 다른 결과가 나오면 새 프로그램의 오류인지 일부러 바꾼 것인지 사람이 구분해야 합니다. 이 수치는 대규모 서비스 한 곳의 사례이므로 비율을 그대로 적용하지는 마세요.
