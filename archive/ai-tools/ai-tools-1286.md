---
id: ai-tools-1286
domain: ai-tools
claim: AI 에이전트에게 오류를 고치게 했다면, 고치기 전 코드에서는 실패하고 고친 뒤에는 통과하는 시험을 하나 함께 추가하게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-15'
  quote: added a test that failed on the old code and passed on the new
  source: Anthropic Engineering 블로그
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 테스트
- 버그수정
- 에이전트
---
AI가 '고쳤다'고 해도 정말 그 오류를 잡았는지는 따로 증명해야 합니다. 앤트로픽의 에이전트는 먼저 문제를 일으키는 요청을 직접 만들어 차이를 재현했습니다. 그다음 두 버전의 결과가 같아질 때까지 고치고, 옛 코드에서는 실패하고 새 코드에서는 통과하는 시험을 남겼습니다. 이 시험이 있으면 같은 오류가 다시 생겼을 때 자동으로 드러납니다. 재현하지 못한 추측성 수정은 받아들이지 않는 편이 안전합니다.
