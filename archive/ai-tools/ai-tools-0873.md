---
id: ai-tools-0873
domain: ai-tools
claim: AI 작업에 쌓인 사람의 검토 의견은 AI에게 반복되는 문제끼리 묶어 규칙 초안으로 만들게 한 뒤, 사람이 고쳐 승인해서 CLAUDE.md
  같은 공용 지침 파일에 넣으면 된다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: an agent also went through about 60 of the team’s review comments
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
- CLAUDE.md
- 규칙
- 피드백
- 메모리
---
같은 지적을 사람이 두 번 하지 않으려면 검토 의견이 다음 작업에 자동으로 반영돼야 합니다. Anthropic에서는 에이전트가 팀 검토 의견 약 60건을 훑어 반복되는 문제를 묶고 규칙을 제안했습니다. 엔지니어가 그 규칙을 고쳐 승인한 뒤 CLAUDE.md에 넣었습니다. 반드시 지켜야 하는 규칙은 테스트나 금지 패턴 검사(린트)로도 만들어 기계가 막게 했습니다. 이때 규칙은 AI가 만들게 두지 말고 사람이 승인해야 합니다.
