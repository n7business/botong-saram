---
id: ai-tools-1168
domain: ai-tools
claim: Homebrew로 클로드 코드를 설치할 때 새 기능보다 안정성이 중요하다면 'claude-code'를 골라야 한다. 이 버전은 보통 약
  일주일 늦게 나오지만 큰 문제가 생긴 배포는 건너뛰고, 'claude-code@latest'는 새 버전이 나오는 즉시 받는다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-11'
  quote: '`claude-code` tracks the stable release channel, which is typically about
    a week behind and skips releases with major regressions.'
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
- Homebrew
- 안정채널
- 설치
verified_by: 공식 출처
mentions: 1
---
Homebrew에는 클로드 코드 설치 항목이 두 가지 있습니다. 'claude-code'는 안정(stable) 채널이라 최신판보다 보통 일주일쯤 늦지만, 큰 오류가 있는 배포는 건너뜁니다. 'claude-code@latest'는 새 버전이 나오자마자 받습니다. 업무 자동화를 돌리는 컴퓨터라면 갑작스러운 오류를 피할 수 있는 'claude-code'가 낫습니다. 어느 쪽이든 자동 업데이트는 되지 않으므로 업그레이드 명령은 직접 실행해야 합니다.
