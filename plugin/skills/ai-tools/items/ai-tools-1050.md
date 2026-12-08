# 클로드 코드를 Homebrew나 WinGet으로 설치했다면 자동으로 업데이트되지 않으므로, 'brew upgrade claude-code'나 'winget upgrade Anthropic.ClaudeCode'를 정기적으로 실행해야 새 기능과 보안 수정을 받을 수 있다.

🏛 공식 발표 · Claude Code 공식 문서

공식 설치 스크립트(curl·irm)로 깐 클로드 코드는 백그라운드에서 스스로 최신 버전으로 업데이트됩니다. 반면 Homebrew와 WinGet으로 설치한 경우에는 자동 업데이트가 되지 않습니다. 그대로 두면 보안 수정과 버그 수정을 받지 못한 옛 버전을 계속 쓰게 됩니다. Homebrew는 'brew upgrade claude-code'(또는 'brew upgrade claude-code@latest'), WinGet은 'winget upgrade Anthropic.ClaudeCode'를 주기적으로 실행하세요. 업데이트를 신경 쓰기 어렵다면 처음부터 공식 설치 스크립트로 설치하는 편이 낫습니다.

- 근거 policy · 처음 2026-12-08 · 최근 확인 2026-12-08 · 재검토 2027-01-07 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-08 · https://code.claude.com/docs/en/overview
  > Homebrew installations do not auto-update.
