---
id: ai-tools-1166
domain: ai-tools
claim: 클로드 코드 설치 명령을 넣은 뒤 화면에 진행 표시가 없어도 멈춘 것이 아니므로 중간에 끄지 말고, 설치가 끝나면 새 터미널 창을 열어
  'claude --version'으로 버전 번호가 나오는지 확인해야 한다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-11'
  quote: The install command shows no progress while it downloads Claude Code.
  source: Claude Code 공식 문서
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설치
- PATH
- 문제해결
verified_by: 공식 출처
merged_into: ai-tools-1055
---
공식 설치 명령은 다운로드하는 동안 진행 상황을 보여 주지 않습니다. 멈춘 줄 알고 창을 닫지 말고 끝날 때까지 기다리세요. 설치가 끝나면 기존 창이 아니라 새 터미널 창을 열고 'claude --version'을 입력합니다. 버전 번호 뒤에 '(Claude Code)'가 나오면 제대로 설치된 것입니다. 'claude'를 찾을 수 없다고 나오면 설치 폴더가 PATH에 아직 등록되지 않은 것이므로 공식 문서의 'Fix your PATH' 안내를 따르면 됩니다.
