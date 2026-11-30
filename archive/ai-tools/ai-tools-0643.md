---
id: ai-tools-0643
domain: ai-tools
claim: 클로드 코드와 코덱스 같은 AI 코딩 도구를 함께 쓴다면 규칙 파일을 도구마다 따로 만들지 말고, 클로드 코드도 AGENTS.md를 읽게
  해서 두 도구가 같은 규칙 파일과 스킬을 쓰도록 맞춰 두어야 한다. 그래야 규칙을 한 곳에서 관리할 수 있고, 한 서비스에 장애가 나도 다른 도구로
  바로 이어서 작업할 수 있다.
status: verified
evidence: consensus
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4043/
  author: 곰씨네 IT 블로그
  seen: '2026-11-20'
  quote: 9월 초 클로드 서비스에 장애 가 발생하면서 반나절 동안 열어 둔 세션이 모두 멈춘 일이 발생했습니다.
  source: 요즘IT
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-11-23'
  quote: Claude Code can read that in place of a CLAUDE.md
  source: Claude Code 공식 문서
first_seen: '2026-11-20'
last_confirmed: '2026-11-23'
review_by: '2026-12-23'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 코덱스
- 장애대비
- AGENTS.md
- 이중화
verified_by: 공식 출처
mentions: 2
---
화자는 9월 초 클로드 서비스 장애로 열어 둔 세션 열 개 가까이가 반나절 동안 모두 멈추는 일을 겪었습니다. 그 뒤 오픈AI 코덱스를 추가하고, 어느 도구에서 작업하든 같은 절차를 따르게 했습니다. 방법은 이렇습니다. 클로드 코드가 읽는 CLAUDE.md 맨 위에 @AGENTS.md를 넣어 코덱스용 AGENTS.md와 같은 규칙을 쓰게 합니다. 스킬 원본은 .agents/skills 폴더 한 곳에 두고 동기화 스크립트로 다른 폴더에 반영합니다. 이렇게 해 두자 클로드로 하던 작업을 코덱스가 인계 문서를 읽고 이어받을 수 있었습니다.
