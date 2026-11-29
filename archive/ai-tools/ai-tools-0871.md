---
id: ai-tools-0871
domain: ai-tools
claim: 기존 시스템을 계속 쓰면서 새 시스템으로 옮기는 동안에는, 기존 시스템을 고치면 새 시스템에도 같은 수정을 하거나 예외 승인을 받도록
  규칙을 정해 두어야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: a merge check that required anyone changing the Python code to make a matching
    change in Rust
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
- 병행운영
- 변경관리
---
옮기는 동안에도 기존 시스템은 계속 바뀌므로, 새 시스템이 맞춰야 할 기준도 함께 움직입니다. 기존 쪽만 고치고 새 쪽을 놓치면 막상 갈아탈 때 차이가 생깁니다. Anthropic은 Python 코드를 바꾸는 사람이 Rust 쪽에도 같은 변경을 하거나 예외를 요청해야만 반영되는 검사를 두었습니다. 작은 회사라면 체크리스트 한 줄로 두어도 됩니다.
