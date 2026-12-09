---
id: ai-tools-1130
domain: ai-tools
claim: 다른 AI 코딩 도구용 AGENTS.md를 이미 써 왔다면 클로드 코드용 CLAUDE.md를 처음부터 다시 만들지 않아도 된다. 클로드
  코드는 CLAUDE.md 대신 AGENTS.md를 읽을 수 있다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: Claude Code can read that in place of a CLAUDE.md
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- AGENTS.md
- 규칙파일
merged_into: ai-tools-1012
---
코덱스 같은 다른 코딩 에이전트를 쓰면서 저장소에 AGENTS.md를 만들어 두었다면 클로드 코드도 그 파일을 읽을 수 있습니다. 규칙 파일을 두 벌로 따로 관리하면 한쪽만 고쳐지고 내용이 서로 어긋나기 쉽습니다. 먼저 기존 AGENTS.md를 그대로 써 보고, 클로드 코드에만 필요한 내용이 생기면 그때 나누는 것이 관리하기 편합니다.
