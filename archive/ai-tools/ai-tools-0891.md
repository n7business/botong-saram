---
id: ai-tools-0891
domain: ai-tools
claim: AI에게 오류를 고치게 할 때는 바로 고치게 하지 말고, 먼저 그 문제를 똑같이 일으키는 예시로 재현하게 한 뒤 고친 다음에는 '고치기
  전엔 실패하고 고친 뒤엔 통과하는' 테스트를 함께 남기게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-30'
  quote: added a test that failed on the old code and passed on the new
  source: Anthropic Engineering 블로그
first_seen: '2026-11-30'
last_confirmed: '2026-11-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI코딩
- 버그수정
- 테스트
- 재현
---
AI는 원인을 짐작만 하고 엉뚱한 곳을 고칠 수 있습니다. 그래서 먼저 문제를 일으키는 입력을 직접 만들어 같은 문제가 나오는지 확인하게 합니다. 같은 문제가 나오지 않으면 짐작이 틀린 것이니 다시 찾게 합니다. 고친 뒤에는 예전 코드에서는 실패하고 새 코드에서는 통과하는 테스트를 하나 남기게 하세요. 그래야 같은 문제가 다시 생겨도 바로 잡힙니다. Anthropic은 API를 옮길 때 AI 에이전트에게 이 순서대로 일하게 했습니다.
