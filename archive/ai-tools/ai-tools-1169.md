---
id: ai-tools-1169
domain: ai-tools
claim: 윈도우에서 WSL 없이 클로드 코드를 쓴다면 Git for Windows를 먼저 설치해야 클로드 코드가 Bash 도구를 쓸 수 있다.
  설치하지 않으면 PowerShell로 대신 실행되므로 Bash 명령으로 쓴 스킬이나 지시문이 그대로 돌지 않을 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-11'
  quote: If Git for Windows is not installed, Claude Code uses PowerShell as the shell
    tool instead.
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
- 윈도우
- Git for Windows
- 설치
verified_by: 공식 출처
mentions: 1
---
공식 문서는 WSL이 아닌 일반 윈도우 환경에 Git for Windows 설치를 권장합니다. Git for Windows가 없으면 클로드 코드는 Bash 대신 PowerShell을 셸 도구로 씁니다. 인터넷에서 받은 스킬이나 맥에서 쓰던 지시문은 대부분 Bash 명령으로 되어 있으므로, PowerShell 환경에서는 그대로 실행되지 않을 수 있습니다. WSL을 쓰고 있다면 Git for Windows는 필요 없습니다.
