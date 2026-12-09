---
id: ai-tools-1124
domain: ai-tools
claim: AI에게 기존 프로그램이나 업무 시스템을 새로 만들게 했다면 'AI가 돌린 테스트를 다 통과했다'는 보고만 믿고 바꾸지 말아야 하며,
  실제 업무 데이터를 기존 것과 새 것에 함께 넣어 결과가 같은지 비교한 뒤에 바꿔야 한다.
status: verified
evidence: observed
confidence: 0.8
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-10'
  quote: Verification, not generation, had become the bottleneck.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI코딩
- 검증
- 시스템교체
- 테스트
verified_by: 실무자 실측(단일 출처)
mentions: 1
---
Anthropic이 AI를 써서 자사 API를 Python에서 Rust로 옮길 때, 새 버전은 4월에 테스트를 약 98% 통과했습니다. 그런데 실제 운영 요청에 넣어 보니 입력이 기존과 똑같이 나온 경우는 약 4분의 1뿐이었습니다. 테스트가 담지 못한 실제 사용 사례가 있었고, 흔한 버그 하나가 수많은 요청에서 반복해 나타났기 때문입니다. 주문 관리 프로그램이나 엑셀 자동화를 AI로 다시 만들게 했다면 지난달 실제 주문이나 거래 내역을 옛것과 새것에 똑같이 넣고 결과를 하나씩 대조하세요. 결과가 맞을 때 바꾸면 됩니다. 프로그램을 만드는 일보다 결과가 맞는지 확인하는 일이 더 오래 걸린다고 보고 일정을 잡아야 합니다.
