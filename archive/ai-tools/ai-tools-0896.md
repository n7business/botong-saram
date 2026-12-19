---
id: ai-tools-0896
domain: ai-tools
claim: AI가 낸 수정안을 반려했다면 반려한 결정, 그 이유, 올바른 해결 방법을 AI 메모리에 노트로 남기게 해야 한다. 그래야 같은 문제가
  다른 모습으로 다시 나타나도 AI가 또 임시방편을 만들지 않고 이미 아는 문제로 연결한다.
status: merged
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-30'
  quote: saved a note to memory explaining the decision, the reason for it, and the
    correct fix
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
- AI메모리
- 검토
- 임시방편
- 규칙
merged_into: ai-tools-0973
---
사람이 반려한 이유를 남겨 두지 않으면 AI는 같은 문제를 만날 때마다 또 쉬운 우회로를 내놓습니다. 반려할 때마다 무엇을 왜 거절했고 제대로 고치려면 어떻게 해야 하는지 노트로 남기게 하세요. 올바른 수정이 끝나기 전까지는 새로 들어오는 관련 오류를 이 노트에 연결만 하게 하면 됩니다. Anthropic 사례에서는 올바른 수정에 몇 주가 걸리는 동안 에이전트들이 이 노트를 보고 같은 문제임을 알아보고 다른 우회로를 만들지 않았습니다.
