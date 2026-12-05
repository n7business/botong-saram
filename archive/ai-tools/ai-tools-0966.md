---
id: ai-tools-0966
domain: ai-tools
claim: 맥에서 Homebrew로 클로드 코드를 설치할 때 안정성이 중요하면 'claude-code'를 고르면 된다. 이 버전은 최신판보다 일주일쯤
  늦지만 큰 문제가 있는 버전은 건너뛴다.
status: merged
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: skips releases with major regressions.
  source: Claude Code 공식 문서
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설치
- Homebrew
- 맥
merged_into: ai-tools-0833
---
Homebrew에서는 클로드 코드를 두 가지 버전 중에서 골라 설치할 수 있습니다. 'claude-code'는 안정 버전으로, 보통 최신판보다 일주일쯤 늦게 나오고 큰 문제가 생긴 버전은 건너뜁니다. 'claude-code@latest'는 새 버전이 나오는 즉시 받습니다. 업무용으로 매일 쓴다면 안정 버전을 고르는 것이 무난합니다. 어느 쪽이든 자동 업데이트는 되지 않으니 업그레이드 명령을 직접 실행해야 합니다.
