---
id: ai-tools-0961
domain: ai-tools
claim: 클로드 코드를 설치한 뒤에는 터미널 창을 새로 열고 'claude --version'을 실행해 버전 번호가 나오는지 확인해야 하며, 'claude를
  찾을 수 없다'고 나오면 다시 설치하지 말고 PATH 설정부터 고쳐야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: open a new terminal window and run `claude --version`.
  source: Claude Code 공식 문서
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-11-28'
  quote: open a new terminal window and run `claude --version`
  source: Claude Code 공식 문서
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2026-12-28'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설치
- 문제해결
verified_by: 공식 출처
mentions: 2
---
설치 명령은 내려받는 동안 진행 상황을 보여 주지 않으니, 끝날 때까지 기다리면 됩니다. 설치가 끝나면 지금 쓰던 창이 아니라 터미널 창을 새로 열고 'claude --version'을 실행합니다. 버전 번호가 나오면 제대로 설치된 것입니다. 'claude'를 찾을 수 없다는 메시지가 나오면 설치 폴더가 아직 PATH에 등록되지 않은 것이므로 공식 문서의 'Fix your PATH' 안내를 따르면 됩니다.
