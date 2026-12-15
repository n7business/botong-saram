---
id: ai-tools-1218
domain: ai-tools
claim: AI로 기존 엑셀·프로그램을 새로 만들어 바꿀 때는 시험 통과율만 믿지 말고, 옛것을 끄기 전에 실제 업무 데이터를 양쪽에 똑같이 넣어
  결과가 같은지 비교해야 한다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-12'
  quote: Our Rust API passed about 98% of its tests in April, yet only about a quarter
    of inputs matched on production traffic
  source: Anthropic Engineering 블로그
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 검증
- 마이그레이션
- 병행운영
- AI코딩
verified_by: 실무자 실측(단일 출처)
mentions: 1
---
시험은 누군가 미리 생각해 둔 경우만 확인하므로, 실제 업무에서 쓰는 특이한 경우는 빠지기 쉽습니다. Anthropic의 새 API는 시험을 약 98% 통과했지만, 실제 요청으로 비교하니 입력이 일치한 경우는 약 4분의 1뿐이었습니다. 실제로는 자주 나오는 버그 하나가 수많은 건에서 틀린 결과를 낼 수도 있습니다. 바꾸기 전 일정 기간은 옛것과 새것을 함께 돌리고, 같은 자료에서 결과가 다른 건을 모아 원인을 고친 뒤 넘어가세요.
