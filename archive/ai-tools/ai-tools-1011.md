---
id: ai-tools-1011
domain: ai-tools
claim: 기존 프로그램이나 업무 방식을 AI로 새로 옮길 때는 '모르면 추측하지 말고 원래 것이 하던 그대로 옮기라'는 규칙을 주고, 이미 옮긴
  부분에서도 추측으로 쓴 곳을 찾아 다시 점검하게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-06'
  quote: an engineer made it a rule to port exactly what Python did.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마이그레이션
- 규칙파일
- 코딩에이전트
mentions: 1
---
AI는 원래 프로그램이 어떻게 동작하는지 확실히 모르면 그럴듯하게 추측해서 채워 넣습니다. Anthropic에서는 에이전트가 원래 동작을 추측한 일이 드러나자 엔지니어가 '원래 동작을 그대로 옮긴다'는 규칙을 만들었습니다. 이 규칙으로 기존 코드를 다시 대조한 에이전트는 추측에 기댄 곳을 7군데 더 찾았습니다. 옮기기 작업을 맡길 때는 이 규칙을 규칙 파일에 적어 두고, 작업이 끝난 뒤 규칙과 대조해 점검하게 하세요.
