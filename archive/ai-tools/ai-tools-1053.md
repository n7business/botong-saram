---
id: ai-tools-1053
domain: ai-tools
claim: 클로드 코드로 정기 작업을 예약할 때 컴퓨터가 꺼져 있어도 돌아가야 하면 클라우드 예약 작업을 써야 한다. 내 컴퓨터의 파일이나 프로그램을
  직접 써야 하면 데스크톱 예약 작업을 써야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-08'
  quote: they keep running even when your computer is off
  source: Claude Code 공식 문서
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-01-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 예약작업
- 자동화
- 클라우드
verified_by: 공식 출처
---
클로드 코드의 예약 실행은 두 가지입니다. 클라우드 예약 작업(옛 이름 routines)은 클라우드에서 돌아가므로 컴퓨터를 꺼도 계속 실행되고, API 호출이나 깃허브 이벤트로도 시작할 수 있습니다. 웹·데스크톱 앱에서 만들거나 CLI에서 '/schedule'로 만듭니다. 데스크톱 예약 작업은 내 컴퓨터에서 돌아가므로 로컬 파일과 도구를 직접 쓸 수 있지만, 컴퓨터가 켜져 있어야 합니다. 작업에 로컬 파일이 필요한지, 컴퓨터를 늘 켜 둘 수 있는지를 보고 고르세요.
