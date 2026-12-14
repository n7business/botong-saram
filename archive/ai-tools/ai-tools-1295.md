---
id: ai-tools-1295
domain: ai-tools
claim: CLAUDE_CONFIG_DIR로 계정이나 설정 폴더를 나눠 클로드 코드를 쓴다면, v2.1.347부터 ~/.claude의 전역 지침이
  읽히지 않으므로 그 폴더의 CLAUDE.md에 @~/.claude/CLAUDE.md 한 줄을 넣어야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-15'
  quote: 'Changed (breaking) `CLAUDE_CONFIG_DIR`: when it''s set, `~/.claude` instructions
    stop loading.'
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- claude-md
- settings
- breaking-change
- 2.1.347
verified_by: 공식 출처
---
계정을 여러 개 쓰려고 CLAUDE_CONFIG_DIR 환경 변수로 설정 폴더를 바꿔 둔 경우의 변경입니다. v2.1.347부터는 이 값이 설정돼 있으면 ~/.claude에 적어 둔 지침이 더 이상 읽히지 않습니다. 업데이트하고 나서 평소 지키던 전역 규칙을 클로드가 갑자기 무시한다면 이 변경 때문일 수 있습니다. 바꿔 둔 설정 폴더의 CLAUDE.md에 @~/.claude/CLAUDE.md를 추가하세요. rules 폴더를 쓴다면 ~/.claude/rules로 링크를 걸어 두세요.
