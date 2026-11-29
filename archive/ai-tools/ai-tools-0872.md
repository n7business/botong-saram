---
id: ai-tools-0872
domain: ai-tools
claim: AI 에이전트에게는 실제 고객에게 영향이 없는 격리된 시험 환경에서 마음껏 시도하고 실패하게 두고, 사람은 실제로 반영하기 직전의 수정안만
  검토하면 검토 시간을 아낄 수 있다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: Inside the sandbox, a wrong guess cost an agent only a few seconds and had
    no impact on users.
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
- 에이전트
- 샌드박스
- 사람검토
---
AI가 시도할 때마다 사람이 검토하고 배포까지 거치게 하면 피드백 한 번에 몇 시간에서 며칠이 걸립니다. Anthropic은 에이전트마다 클라우드 샌드박스를 주고, 1초 안에 끝나는 비교 검사를 돌리게 했습니다. 그러자 틀린 추측 하나에 드는 비용이 몇 초로 줄었고 사용자에게는 아무 영향이 없었습니다. 사람은 실제 반영 직전에 수정안을 검토하고, 그 차이가 버그인지 의도한 변경인지처럼 검사로는 답할 수 없는 질문에 집중했습니다.
