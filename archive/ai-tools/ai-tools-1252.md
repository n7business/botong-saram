---
id: ai-tools-1252
domain: ai-tools
claim: AI 에이전트에게 고칠 일을 맡길 때는 실제 업무와 떨어진 사본(샌드박스)에서 마음껏 시도하게 하고, 실제 시스템에 반영하기 직전 한
  곳에서만 사람이 검토하게 하면 검토 부담을 줄이면서도 안전하다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-13'
  quote: Inside the sandbox, a wrong guess cost an agent only a few seconds and had
    no impact on users.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-13'
last_confirmed: '2026-12-13'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 샌드박스
- 사람검토
- 에이전트
- 작업흐름
---
에이전트가 추측할 때마다 사람이 검토하고 반영하면 결과를 받는 데 몇 시간에서 며칠이 걸렸습니다. Anthropic은 에이전트를 실제 서비스와 분리된 작업 공간으로 옮겨 1초 안에 결과를 확인하게 했고, 그 안에서는 틀린 추측이 몇 초만 날릴 뿐 손님에게 아무 영향도 주지 않았습니다. 사람은 사본 단계를 넘어 실제로 반영할 수정안만 검토했습니다. 사장도 AI의 시도 하나하나를 보는 대신, 실제 파일이나 시스템에 반영하기 직전의 결과만 확인하는 관문을 두면 됩니다.
