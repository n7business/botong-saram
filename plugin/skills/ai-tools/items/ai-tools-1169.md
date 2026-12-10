# 윈도우에서 WSL 없이 클로드 코드를 쓴다면 Git for Windows를 먼저 설치해야 클로드 코드가 Bash 도구를 쓸 수 있다. 설치하지 않으면 PowerShell로 대신 실행되므로 Bash 명령으로 쓴 스킬이나 지시문이 그대로 돌지 않을 수 있다.

🏛 공식 발표 · Claude Code 공식 문서

공식 문서는 WSL이 아닌 일반 윈도우 환경에 Git for Windows 설치를 권장합니다. Git for Windows가 없으면 클로드 코드는 Bash 대신 PowerShell을 셸 도구로 씁니다. 인터넷에서 받은 스킬이나 맥에서 쓰던 지시문은 대부분 Bash 명령으로 되어 있으므로, PowerShell 환경에서는 그대로 실행되지 않을 수 있습니다. WSL을 쓰고 있다면 Git for Windows는 필요 없습니다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://code.claude.com/docs/en/overview
  > If Git for Windows is not installed, Claude Code uses PowerShell as the shell tool instead.
