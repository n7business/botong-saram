---
id: ai-tools-1008
domain: ai-tools
claim: AI로 기존 프로그램이나 업무 도구를 새로 만들어 바꿀 때는 테스트 통과율만 믿지 말아야 한다. 실제 업무 자료를 옛 도구와 새 도구에
  똑같이 넣어 결과가 같은지 비교해야 한다.
status: merged
evidence: observed
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-06'
  quote: Our Rust API passed about 98% of its tests in April, yet only about a quarter
    of inputs matched on production traffic
  source: Anthropic Engineering 블로그
first_seen: '2026-12-06'
last_confirmed: '2026-12-07'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 검증
- 마이그레이션
- 테스트
verified_by: 실무자 실측(단일 출처)
merged_into: ai-tools-1124
---
AI가 만든 새 도구는 준비된 시험 사례를 대부분 통과해도 실제 자료에서는 결과가 다를 수 있습니다. 시험 사례에는 누군가 미리 떠올린 경우만 들어 있기 때문입니다. Anthropic 사례에서는 새 버전이 테스트의 약 98%를 통과했지만, 실제 요청과 비교하니 입력이 원래 버전과 같았던 비율은 약 4분의 1에 그쳤습니다. 이모지 같은 특수문자를 처리하는 방식이 조금 다른 것처럼 작은 차이였지만, 자주 쓰는 경우에서 생기는 오류 하나가 수많은 불일치를 만들었습니다. 바꾸기 전에 한동안 옛 도구와 새 도구를 함께 돌리고 같은 자료를 넣어 결과를 대조하세요.
