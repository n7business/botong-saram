---
id: ai-tools-1523
domain: ai-tools
claim: 고객 정보가 든 프로그램의 오류를 AI에게 맡길 때는 고객 내용을 그대로 넘기지 말고, 어느 단계에서 어떻게 달라졌는지만 알려 준 뒤
  가짜 데이터로 오류를 재현하게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic
  seen: '2026-12-30'
  quote: So instead of looking at text, we recorded the shape of each difference,
    such as where it happened in the service and how big it was.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 개인정보
- 오류 해결
- AI 코딩
- 가짜 데이터
---
앤트로픽은 고객의 요청과 답변을 읽지 않고 오류를 찾기 위해, 문제가 생긴 단계와 위치, 길이 차이만 기록했습니다. AI는 이 기록으로 원인을 추측하고 직접 만든 요청으로 같은 오류를 재현한 뒤 수정했습니다. 작은 사업장에서도 고객 이름이나 연락처 대신 '예약 저장 단계에서 전화번호 칸이 한 글자 짧게 저장됨'처럼 적어 주면 됩니다. 그다음 가짜 고객 정보로 같은 오류가 나는지 먼저 확인하고 고치게 하세요. 가짜 데이터로는 고쳐졌어도 실제 환경에서는 오류가 남을 수 있으므로, 반영한 뒤 같은 오류가 사라졌는지 다시 확인해야 합니다.
