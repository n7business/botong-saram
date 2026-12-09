---
id: ai-tools-1087
domain: ai-tools
claim: 클로드 코드를 따로 업데이트할 여유가 없다면 Homebrew·WinGet보다 공식 기본 설치(Native Install)를 골라야 한다.
  기본 설치는 백그라운드에서 자동으로 최신 버전을 유지한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-09'
  quote: Native installations automatically update in the background to keep you on
    the latest version.
  source: Claude Code 공식 문서
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 설치
- 업데이트
verified_by: 공식 출처
---
공식 문서는 기본 설치(Native Install)를 권장 방식으로 둡니다. 이 방식으로 설치하면 클로드 코드가 백그라운드에서 스스로 업데이트됩니다. Homebrew나 WinGet으로 설치하면 자동 업데이트가 되지 않아 업그레이드 명령을 직접 돌려야 합니다. 업데이트를 챙길 사람이 따로 없는 작은 사무실이라면 기본 설치가 보안 수정을 놓칠 위험이 적습니다.
