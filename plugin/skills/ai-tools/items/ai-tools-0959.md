# 클로드 코드를 Homebrew나 WinGet으로 설치했다면 자동으로 업데이트되지 않으므로, 보안 수정을 받으려면 업그레이드 명령을 직접 주기적으로 실행해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

클로드 코드는 설치 방법에 따라 업데이트 방식이 다릅니다. 공식 설치 명령(네이티브 설치)으로 깔면 백그라운드에서 알아서 최신 버전으로 바뀝니다. Homebrew나 WinGet으로 깔았다면 자동 업데이트가 되지 않습니다. 맥은 'brew upgrade claude-code', 윈도우는 'winget upgrade Anthropic.ClaudeCode'를 주기적으로 실행해야 새 기능과 보안 수정을 받을 수 있습니다. 업데이트를 신경 쓰기 싫다면 처음부터 공식 권장인 네이티브 설치를 고르면 됩니다.

- 근거 policy · 처음 2026-12-05 · 최근 확인 2026-12-05 · 재검토 2027-01-04 · 검증 공식 출처

## 출처
- Anthropic (Claude Code Docs) · 2026-12-05 · https://code.claude.com/docs/en/overview
  > Homebrew installations do not auto-update.
