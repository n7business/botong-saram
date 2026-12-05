# 윈도우 PC에서 WSL 없이 클로드 코드를 쓴다면 Git for Windows를 먼저 설치해야 한다. 설치하지 않으면 클로드 코드가 Bash 대신 PowerShell로 명령을 실행하기 때문이다.

🏛 공식 발표 · Claude Code 공식 문서

윈도우에 WSL 없이 클로드 코드를 바로 설치했다면 Git for Windows를 함께 설치하는 것이 공식 권장입니다. Git for Windows가 없으면 클로드 코드는 Bash 대신 PowerShell로 명령을 실행합니다. 인터넷에 있는 안내나 예제 명령은 대부분 Bash 기준이라, Git for Windows를 깔아 두면 그대로 따라 하기가 쉽습니다. WSL 환경에서 쓴다면 따로 설치하지 않아도 됩니다.

- 근거 policy · 처음 2026-12-05 · 최근 확인 2026-12-05 · 재검토 2026-12-28 · 검증 공식 출처

## 출처
- Anthropic (Claude Code Docs) · 2026-12-05 · https://code.claude.com/docs/en/overview
  > Git for Windows is recommended on native Windows so Claude Code can use the Bash tool.
