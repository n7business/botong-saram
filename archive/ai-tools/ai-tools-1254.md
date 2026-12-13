---
id: ai-tools-1254
domain: ai-tools
claim: AI 에이전트의 결과를 검토하면서 한 지적은 그 자리에서 끝내지 말고 규칙으로 기록해 모든 에이전트가 따르게 해야, 같은 교정을 두 번
  하지 않는다.
status: merged
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-13'
  quote: We didn’t want engineers to have to make the same correction twice
  source: Anthropic Engineering 블로그
first_seen: '2026-12-13'
last_confirmed: '2026-12-14'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 메모리
- 규칙
- 검토
- 에이전트
merged_into: ai-tools-1268
---
에이전트 결과를 검토하면서 고쳐 준 내용이 대화 안에만 남으면 다음 에이전트가 같은 실수를 되풀이합니다. Anthropic은 엔지니어가 같은 교정을 두 번 하지 않도록 검토에서 나온 지적과 에이전트가 스스로 배운 점을 기록해 모든 에이전트에 적용했습니다. 직원 대신 AI에게 일을 맡기는 사업장도 '이렇게 하지 마'라고 고쳐 준 내용을 공용 지침(CLAUDE.md·스킬 등)에 바로 옮겨 적어 두어야 합니다.
