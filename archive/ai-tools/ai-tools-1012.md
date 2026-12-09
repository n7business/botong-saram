---
id: ai-tools-1012
domain: ai-tools
claim: 코덱스 같은 다른 코딩 에이전트용 AGENTS.md가 프로젝트에 이미 있다면, 클로드 코드용 CLAUDE.md에 같은 규칙을 다시 베껴
  적지 않아도 된다. 클로드 코드는 CLAUDE.md 대신 AGENTS.md를 읽을 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-06'
  quote: If your repository already has an AGENTS.md for other coding agents, Claude
    Code can read that in place of a CLAUDE.md.
  source: Claude Code 공식 문서
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- AGENTS.md
- CLAUDE.md
- 규칙파일
verified_by: 공식 출처
mentions: 1
---
여러 AI 코딩 도구를 함께 쓰면 규칙 파일이 도구마다 따로 생기기 쉽습니다. 클로드 코드는 저장소에 AGENTS.md가 있으면 CLAUDE.md 대신 그 파일을 읽을 수 있습니다. 같은 규칙을 두 파일에 복사해 두면 한쪽만 고쳐져 내용이 어긋날 수 있으니, 공통 규칙은 한 파일에 두는 편이 낫습니다. 클로드 코드에만 필요한 내용이 있을 때만 따로 나누어 적으면 됩니다.
