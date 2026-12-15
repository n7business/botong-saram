---
id: ai-tools-1219
domain: ai-tools
claim: 옛 프로그램과 새 프로그램을 나란히 돌려 비교할 때는 결제·청구·발송처럼 실제 효력이 생기는 동작이 두 번 일어나지 않도록 한쪽에서만
  실행되게 해야 한다.
status: merged
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-12'
  quote: We had to ensure that a request only counted once toward a customer’s limits
    and bill.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-12'
last_confirmed: '2026-12-13'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 병행운영
- 결제
- 중복청구
- 마이그레이션
merged_into: ai-tools-1330
---
같은 주문이나 요청을 두 프로그램에 넣어 비교하면, 결제·사용량 집계·문자 발송 같은 동작이 두 번 실행될 수 있습니다. Anthropic은 두 버전을 비교하는 동안 한 요청이 고객의 한도와 청구에 한 번만 잡히도록 따로 장치를 두었습니다. 비교용으로 돌리는 새 프로그램에서는 결제·발송·장부 기록을 끄거나 가짜 연결로 바꾸고, 결과값만 비교하세요.
