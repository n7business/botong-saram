---
id: growth-1086
domain: growth
claim: AI 상담이 주문 조회나 접수 같은 외부 작업을 하게 할 때는 그 작업이 실패하면 어떻게 할지도 지시문에 적어 둬야 하며, 채널톡 프로시저는
  실패해도 자동으로 다시 시도하거나 상담원을 연결하지 않는다고 채널톡 블로그는 안내한다.
status: candidate
evidence: policy
confidence: 0.75
sources:
- url: https://channel.io/kr/blog/articles/ai-case-pulio-29aa0d32
  author: 채널톡 블로그 (Lena)
  seen: '2026-12-23'
  quote: 외부 작업이 실패해도 자동으로 다시 시도하거나 상담원을 연결하지 않아요.
  source: 채널톡 블로그
first_seen: '2026-12-23'
last_confirmed: '2026-12-23'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI상담
- 채널톡
- 자동화
- 예외처리
---
채널톡 알프의 프로시저로 주문 조회나 접수를 자동화한다면, 성공했을 때의 절차만 적지 말고 실패했을 때의 절차도 함께 적으세요. 이 기능은 외부 작업이 실패해도 스스로 다시 시도하거나 상담원에게 넘기지 않습니다. 예를 들어 '조회가 안 되면 고객에게 사정을 알리고 상담원에게 연결한다'처럼 한 줄을 넣어 둘 수 있습니다. 조건을 나눌 때는 위에서부터 처음 맞는 조건 하나만 실행되므로 구체적인 조건을 위쪽에 두고, 주문 조회는 조건을 나누기 전에 두세요. 다른 상담 도구는 동작이 다를 수 있으니 해당 도구의 안내를 따로 확인하세요.
