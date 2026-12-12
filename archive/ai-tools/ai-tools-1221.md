---
id: ai-tools-1221
domain: ai-tools
claim: 클로드 코드 예약 작업을 컴퓨터가 꺼져 있을 때도 돌려야 한다면 데스크톱 예약 작업이 아니라 클라우드 예약 작업으로 만들어야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-12'
  quote: they keep running even when your computer is off
  source: Claude Code 공식 문서
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 예약작업
- 자동화
verified_by: 공식 출처
---
클로드 코드의 예약 작업은 두 가지입니다. 클라우드 예약 작업(예전 이름은 루틴)은 클라우드에서 돌기 때문에 내 컴퓨터가 꺼져 있어도 계속 실행됩니다. 웹, 데스크톱 앱, CLI의 /schedule 명령으로 만들 수 있습니다. 데스크톱 예약 작업은 내 컴퓨터에서 돌아서 내 파일과 도구를 바로 쓸 수 있지만, 그만큼 컴퓨터가 켜져 있어야 합니다. 밤새 돌릴 점검처럼 무인으로 돌아가야 하는 일은 클라우드로, 내 컴퓨터 안의 파일이 꼭 필요한 일은 데스크톱으로 고르세요.
