---
id: ai-tools-1177
domain: ai-tools
claim: 윈도우에서 클로드 코드를 쓸 때 명령 결과의 한글이 깨져 보였다면 2.1.345 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-11'
  quote: 'Windows: Fixed garbled command output in Japanese, Chinese and Korean'
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- windows
- 한글
- 업데이트
verified_by: 공식 출처
---
2.1.345에서 윈도우의 한국어·일본어·중국어 명령 출력이 깨지던 문제가 고쳐졌다. PowerShell에서 내려받기와 압축 명령이 느리던 문제도 함께 고쳐졌다. 한글이 깨지면 클로드가 결과를 잘못 읽고 엉뚱하게 판단할 수 있으므로, 깨진 출력을 보고 작업을 이어 가지 말고 먼저 업데이트하는 것이 좋다. 업데이트한 뒤에는 'claude --version'으로 버전을 확인하면 된다.
