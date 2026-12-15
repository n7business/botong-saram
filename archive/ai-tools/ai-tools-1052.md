---
id: ai-tools-1052
domain: ai-tools
claim: 윈도우 PC에서 WSL 없이 클로드 코드를 쓴다면 Git for Windows를 먼저 설치해야 클로드 코드가 Bash 도구를 쓸 수 있다.
  설치하지 않으면 PowerShell을 대신 쓴다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-08'
  quote: Git for Windows is recommended on native Windows so Claude Code can use the
    Bash tool.
  source: Claude Code 공식 문서
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-01-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 윈도우
- 설치
- git
verified_by: 공식 출처
merged_into: ai-tools-1169
---
공식 문서는 WSL을 쓰지 않는 윈도우 환경에 Git for Windows 설치를 권장합니다. Git for Windows가 있어야 클로드 코드가 명령 실행에 Bash 도구를 쓸 수 있고, 없으면 PowerShell을 대신 씁니다. 예제나 안내 문서의 명령어는 대부분 Bash 기준이므로 Git for Windows를 미리 깔아 두면 명령이 어긋나는 일이 줄어듭니다. WSL을 쓴다면 따로 설치할 필요가 없습니다.
