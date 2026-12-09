---
id: ai-tools-1127
domain: ai-tools
claim: 새 시스템을 기존 시스템과 나란히 돌려 비교 시험할 때는 같은 주문이나 요청이 두 번 결제·청구되거나 한도에서 두 번 빠지지 않게, 실제
  처리는 한쪽에서만 하도록 막아 두어야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-10'
  quote: We had to ensure that a request only counted once toward a customer’s limits
    and bill.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 시스템교체
- 병행운영
- 중복결제
- 검증
---
기존 시스템과 새 시스템에 같은 요청을 함께 넣어 비교하는 방법(섀도잉)은 흔히 요청을 두 번 처리해도 괜찮다고 가정합니다. Anthropic은 비교하는 동안에도 요청 하나가 고객의 사용 한도와 청구서에 한 번만 잡히도록 했습니다. 결제, 문자 발송, 재고 차감처럼 실제로 효과가 생기는 처리는 기존 시스템에서만 하세요. 새 시스템은 결과만 계산해 비교하게 해야 합니다.
