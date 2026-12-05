---
id: ai-tools-0959
domain: ai-tools
claim: 클로드 코드를 Homebrew나 WinGet으로 설치했다면 자동으로 업데이트되지 않으므로, 보안 수정을 받으려면 업그레이드 명령을 직접
  주기적으로 실행해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: Homebrew installations do not auto-update.
  source: Claude Code 공식 문서
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-01-04'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설치
- 업데이트
- 보안
verified_by: 공식 출처
---
클로드 코드는 설치 방법에 따라 업데이트 방식이 다릅니다. 공식 설치 명령(네이티브 설치)으로 깔면 백그라운드에서 알아서 최신 버전으로 바뀝니다. Homebrew나 WinGet으로 깔았다면 자동 업데이트가 되지 않습니다. 맥은 'brew upgrade claude-code', 윈도우는 'winget upgrade Anthropic.ClaudeCode'를 주기적으로 실행해야 새 기능과 보안 수정을 받을 수 있습니다. 업데이트를 신경 쓰기 싫다면 처음부터 공식 권장인 네이티브 설치를 고르면 됩니다.
