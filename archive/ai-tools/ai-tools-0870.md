---
id: ai-tools-0870
domain: ai-tools
claim: 기존 시스템을 AI로 옮겨 만들게 할 때는 '기존 동작을 추측하지 말고 그대로 옮겨라'를 규칙으로 적어 두고, 추측해서 옮긴 곳이 한
  번 발견되면 AI에게 나머지 코드에서도 같은 곳을 모두 찾게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: found seven more places where the port had relied on a guess.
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
- 규칙
- CLAUDE.md
- 검증
---
AI는 기존 시스템이 어떻게 동작하는지 모를 때 그럴듯하게 짐작해서 채워 넣기도 합니다. Anthropic에서는 에이전트 하나가 Python 동작을 추측해서 옮긴 일이 있었습니다. 엔지니어가 '기존 동작을 그대로 옮긴다'를 규칙으로 정했고, 다른 에이전트가 그 규칙으로 기존 코드를 다시 훑었더니 추측에 기댄 곳이 7곳 더 나왔습니다. 실수 하나를 고쳤다면 그 실수를 규칙으로 만들고 같은 실수가 다른 곳에도 있는지 찾게 해야 합니다.
