# CLAUDE_CONFIG_DIR로 계정이나 설정 폴더를 나눠 클로드 코드를 쓴다면, v2.1.347부터 ~/.claude의 전역 지침이 읽히지 않으므로 그 폴더의 CLAUDE.md에 @~/.claude/CLAUDE.md 한 줄을 넣어야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

계정을 여러 개 쓰려고 CLAUDE_CONFIG_DIR 환경 변수로 설정 폴더를 바꿔 둔 경우의 변경입니다. v2.1.347부터는 이 값이 설정돼 있으면 ~/.claude에 적어 둔 지침이 더 이상 읽히지 않습니다. 업데이트하고 나서 평소 지키던 전역 규칙을 클로드가 갑자기 무시한다면 이 변경 때문일 수 있습니다. 바꿔 둔 설정 폴더의 CLAUDE.md에 @~/.claude/CLAUDE.md를 추가하세요. rules 폴더를 쓴다면 ~/.claude/rules로 링크를 걸어 두세요.

- 근거 policy · 처음 2026-12-15 · 최근 확인 2026-12-15 · 재검토 2027-01-14 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-15 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Changed (breaking) `CLAUDE_CONFIG_DIR`: when it's set, `~/.claude` instructions stop loading.
