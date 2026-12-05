---
id: ai-tools-1018
domain: ai-tools
claim: 맥에서 클로드 코드의 컴퓨터 사용(computer use) 기능으로 붙여넣기·복사·저장을 시킬 때 한글 키보드가 켜져 있으면 전체 선택만
  되는 문제가 있었으므로, 2.1.337 이상으로 업데이트한 뒤 써야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-06'
  quote: Fixed computer use on a Mac selecting all the text instead of pasting, copying
    or saving when a Korean, Russian or similar keyboard is on
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- computer-use
- mac
- 한글키보드
- 업데이트
verified_by: 공식 출처
---
클로드 코드의 컴퓨터 사용 기능은 화면을 대신 눌러 주고 글자를 쳐 준다. 그런데 맥에서 한글처럼 영어가 아닌 키보드가 켜져 있으면 붙여넣기·복사·저장 단축키가 '전체 선택'으로 잘못 들어가는 문제가 있었다. 이 문제는 2.1.337 버전에서 고쳐졌다. 'claude --version'으로 버전을 확인하고, 낮으면 업데이트한 뒤에 컴퓨터 사용 자동화를 돌려야 한다. 업데이트가 어렵다면 작업하는 동안 입력 소스를 영문으로 바꿔 두면 된다.
