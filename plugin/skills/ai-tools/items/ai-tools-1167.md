# Homebrew나 WinGet으로 클로드 코드를 설치했다면 자동 업데이트가 되지 않으므로 'brew upgrade claude-code'나 'winget upgrade Anthropic.ClaudeCode'를 주기적으로 직접 실행해야 보안 수정을 받을 수 있다.

🏛 공식 발표 · Claude Code 공식 문서

공식 기본 설치는 백그라운드에서 알아서 업데이트되지만, Homebrew와 WinGet으로 설치한 경우는 그렇지 않습니다. 맥에서 Homebrew로 설치했다면 'brew upgrade claude-code'(또는 '@latest'로 설치했다면 'brew upgrade claude-code@latest')를, 윈도우에서 WinGet으로 설치했다면 'winget upgrade Anthropic.ClaudeCode'를 정기적으로 실행하세요. 업데이트하지 않으면 새 기능은 물론 보안 수정도 받지 못합니다. 어떤 방식으로 설치했는지 모르겠다면 먼저 확인하는 것이 좋습니다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://code.claude.com/docs/en/overview
  > Homebrew installations do not auto-update.
