---
id: ai-tools-1330
domain: ai-tools
claim: 옛 시스템과 새 시스템을 나란히 돌려 비교할 때는 결제·발송·사용량 집계 같은 외부 효과가 한 번만 일어나도록 막아 둬야 한다.
status: verified
evidence: policy
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-16'
  quote: We had to ensure that a request only counted once toward a customer’s limits
    and bill.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마이그레이션
- 중복결제
- 섀도잉
- 안전장치
mentions: 1
verified_by: 공식 출처
---
같은 요청을 두 시스템에 넣어 비교하는 방식(섀도잉)은 요청을 두 번 실행해도 괜찮다는 전제를 깔고 있는 경우가 많습니다. 앤트로픽은 비교하는 동안에도 고객 요청이 사용 한도와 요금에 한 번만 반영되도록 따로 장치를 마련했습니다. 소규모 사업장에서도 새 주문 처리·문자 발송·청구 프로그램을 옛것과 함께 시험한다면, 새 쪽은 실제 결제·발송·장부 기록을 하지 않고 결과만 남기게 설정해야 합니다. 그래야 이중 청구나 중복 발송이 생기지 않습니다.
