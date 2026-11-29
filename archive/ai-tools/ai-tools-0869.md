---
id: ai-tools-0869
domain: ai-tools
claim: 기존 시스템과 AI로 새로 만든 시스템에 같은 실제 업무 데이터를 넣어 비교할 때는 결제·청구·사용량 차감이 한 번만 일어나도록 막아
  두어야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: We had to ensure that a request only counted once toward a customer’s limits
    and bill.
  source: Anthropic Engineering 블로그
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 시스템이전
- 병행운영
- 결제
- 검증
---
새 시스템을 검증하려고 실제 주문이나 요청을 두 시스템에 함께 흘려보내면 같은 건이 두 번 처리될 수 있습니다. 결제, 청구, 문자·메일 발송, 재고 차감처럼 밖에 효력이 생기는 일은 기존 시스템에서만 실제로 일어나게 해야 합니다. 새 시스템에서는 계산 결과만 남겨 비교해야 합니다. Anthropic도 API를 옮기면서 같은 요청을 양쪽에서 비교할 때 고객 한도와 청구에는 한 번만 잡히도록 설계했습니다. 흔한 비교 도구는 요청을 두 번 실행해도 괜찮다고 가정하므로 그대로 쓰면 안 됩니다.
