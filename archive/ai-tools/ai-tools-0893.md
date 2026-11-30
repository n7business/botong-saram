---
id: ai-tools-0893
domain: ai-tools
claim: AI가 들어간 기존 시스템과 새 시스템의 결과를 비교할 때는 AI를 양쪽에서 따로 돌리지 말고, 한 번만 돌린 AI 답을 두 시스템에
  똑같이 넣어 비교해야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-30'
  quote: we ran the model once and replayed the model output to Rust.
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
- 시스템이전
- 비교검증
- 비결정성
---
AI는 같은 질문에도 매번 조금씩 다르게 답합니다. 그래서 양쪽에서 따로 AI를 부르면 결과가 달라도 버그 때문인지 AI가 다르게 답했기 때문인지 알 수 없습니다. AI 답은 한 번만 받아 두고, 그 답을 두 시스템에 똑같이 넣어 앞뒤 처리 결과가 정확히 같은지 확인하세요. 이렇게 하면 AI 호출 비용과 사용량도 한 번만 듭니다. Anthropic은 Python API와 Rust API를 비교할 때 이 방법을 썼습니다.
