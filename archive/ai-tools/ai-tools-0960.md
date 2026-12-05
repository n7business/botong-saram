---
id: ai-tools-0960
domain: ai-tools
claim: 윈도우 PC에서 WSL 없이 클로드 코드를 쓴다면 Git for Windows를 먼저 설치해야 한다. 설치하지 않으면 클로드 코드가 Bash
  대신 PowerShell로 명령을 실행하기 때문이다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: Git for Windows is recommended on native Windows so Claude Code can use the
    Bash tool.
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
- 윈도우
- 설치
verified_by: 공식 출처
mentions: 1
---
윈도우에 WSL 없이 클로드 코드를 바로 설치했다면 Git for Windows를 함께 설치하는 것이 공식 권장입니다. Git for Windows가 없으면 클로드 코드는 Bash 대신 PowerShell로 명령을 실행합니다. 인터넷에 있는 안내나 예제 명령은 대부분 Bash 기준이라, Git for Windows를 깔아 두면 그대로 따라 하기가 쉽습니다. WSL 환경에서 쓴다면 따로 설치하지 않아도 됩니다.
