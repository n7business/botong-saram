---
id: ai-tools-1533
domain: ai-tools
claim: 클로드 코드에서 오퍼스 5.5나 소넷 5.5에 작업 강도(effort)를 저장해 두고 썼다면, 5.6으로 바뀐 뒤에는 그 값이 이어지지
  않고 중간(medium)에서 시작하므로 /effort로 다시 정해야 한다.
status: verified
evidence: policy
confidence: 0.93
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-30'
  quote: Changed effort to start at medium on Opus 5.6 and Sonnet 5.6
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 오퍼스5.6
- 소넷5.6
- effort
- 설정
verified_by: 공식 출처
---
v2.1.354부터 대부분의 요금제에서 기본 오퍼스와 소넷이 5.6으로 바뀌었고, 계정에 저장한 5.5 선택도 5.6으로 옮겨집니다. 엔터프라이즈는 관리자가 허용해야 바뀝니다. 이때 5.5에 저장해 둔 작업 강도와 자동 압축 기준은 따라오지 않고, 강도는 중간에서 시작합니다. 결과가 전과 달라졌다면 /effort로 강도를, /autocompact로 압축 기준을 다시 정하세요. 이전 모델로 돌아가려면 /model claude-opus-5-5를 입력하면 됩니다.
