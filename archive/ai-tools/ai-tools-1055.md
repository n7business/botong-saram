---
id: ai-tools-1055
domain: ai-tools
claim: 클로드 코드 설치 명령을 넣은 뒤 진행 표시가 없어도 멈춘 것이 아니므로 중간에 끄지 말고, 설치가 끝나면 새 터미널 창에서 'claude
  --version'으로 버전 번호가 나오는지 확인해야 하며, 'claude'를 찾을 수 없다고 나오면 설치 실패가 아니라 PATH 설정 문제다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-08'
  quote: A working installation prints a version number.
  source: Claude Code 공식 문서
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-11'
  quote: The install command shows no progress while it downloads Claude Code.
  source: Claude Code 공식 문서
first_seen: '2026-12-08'
last_confirmed: '2026-12-11'
review_by: '2027-01-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 설치
- 문제해결
- 입문
verified_by: 공식 출처
mentions: 2
---
설치 명령은 내려받는 동안 진행 표시가 나오지 않으므로, 끝난 뒤 새 터미널 창을 열어 'claude --version'을 실행하세요. 버전 번호가 나오면 제대로 설치된 것입니다. 'claude'를 찾을 수 없다는 메시지가 나오면 설치 폴더가 아직 PATH에 등록되지 않은 것이니, 다시 설치하지 말고 공식 문서의 'Fix your PATH' 안내를 따르세요. 윈도우에서 '&&'가 올바른 구분자가 아니라는 오류가 나오면 CMD 명령을 PowerShell에서 실행한 것이고, 'irm'을 인식하지 못한다는 오류가 나오면 PowerShell 명령을 CMD에서 실행한 것입니다.
