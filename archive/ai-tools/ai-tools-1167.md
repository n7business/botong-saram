---
id: ai-tools-1167
domain: ai-tools
claim: Homebrew나 WinGet으로 클로드 코드를 설치했다면 자동 업데이트가 되지 않으므로 'brew upgrade claude-code'나
  'winget upgrade Anthropic.ClaudeCode'를 주기적으로 직접 실행해야 보안 수정을 받을 수 있다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-11'
  quote: Homebrew installations do not auto-update.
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
- 업데이트
- Homebrew
- WinGet
- 보안
verified_by: 공식 출처
merged_into: ai-tools-1050
---
공식 기본 설치는 백그라운드에서 알아서 업데이트되지만, Homebrew와 WinGet으로 설치한 경우는 그렇지 않습니다. 맥에서 Homebrew로 설치했다면 'brew upgrade claude-code'(또는 '@latest'로 설치했다면 'brew upgrade claude-code@latest')를, 윈도우에서 WinGet으로 설치했다면 'winget upgrade Anthropic.ClaudeCode'를 정기적으로 실행하세요. 업데이트하지 않으면 새 기능은 물론 보안 수정도 받지 못합니다. 어떤 방식으로 설치했는지 모르겠다면 먼저 확인하는 것이 좋습니다.
