---
id: ai-tools-1222
domain: ai-tools
claim: 다른 코딩 AI용으로 저장소에 AGENTS.md를 이미 만들어 두었다면 클로드 코드용 CLAUDE.md를 따로 다시 쓸 필요가 없다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-12'
  quote: Claude Code can read that in place of a CLAUDE.md
  source: Claude Code 공식 문서
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- CLAUDE.md
- AGENTS.md
- 규칙파일
verified_by: 공식 출처
---
CLAUDE.md는 프로젝트 맨 위 폴더에 두는 규칙 파일입니다. 클로드 코드는 세션을 시작할 때마다 이 파일을 읽습니다. 저장소에 다른 코딩 AI용 AGENTS.md가 이미 있다면 클로드 코드는 CLAUDE.md 대신 그 파일을 읽을 수 있습니다. 같은 규칙을 두 파일에 나눠 적으면 한쪽만 고치고 다른 쪽을 빠뜨리기 쉬우니 규칙은 한곳에 모아 관리하세요.
