---
id: ai-tools-1522
domain: ai-tools
claim: AI의 제안을 거절할 때는 '다시 해'로 끝내지 말고 거절한 결정·이유·올바른 해결 방법을 AI가 다음에도 읽는 메모에 남겨야 같은 지적을
  반복하지 않는다.
status: candidate
evidence: anecdote
confidence: 0.76
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic
  seen: '2026-12-30'
  quote: the agent saved a note to memory explaining the decision, the reason for
    it, and the correct fix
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
- AI 에이전트
- 메모리
- CLAUDE.md
- 피드백
---
앤트로픽은 담당자가 AI의 임시방편을 거절했을 때 결정 내용, 이유, 올바른 수정 방법을 메모로 저장하게 했습니다. 이후 같은 문제가 다른 모습으로 나타나자 AI들은 메모를 확인해 이미 아는 문제로 묶었고, 또 다른 임시방편을 만들지 않았습니다. 여러 번 나온 지적은 AI에게 모아서 규칙 초안으로 정리하게 하고, 사람이 고쳐 승인한 것만 CLAUDE.md 같은 지침 파일에 넣으세요. 새 규칙이 생기면 이미 만든 결과물에도 어긋난 곳이 있는지 찾아보게 하는 것이 좋습니다. 앤트로픽은 이 방법으로 추측에 기대어 만든 곳을 일곱 군데 더 찾았습니다.
