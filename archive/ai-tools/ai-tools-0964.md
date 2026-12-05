---
id: ai-tools-0964
domain: ai-tools
claim: 클로드 코드로 정기 작업을 예약할 때, 컴퓨터를 꺼 둔 시간에도 돌아가야 하면 클라우드 예약 작업을 쓰고, 내 컴퓨터의 파일과 프로그램이
  필요하면 데스크톱 예약 작업을 써야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: they keep running even when your computer is off.
  source: Claude Code 공식 문서
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2026-12-28'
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
mentions: 1
---
클로드 코드의 예약 작업은 두 가지입니다. 클라우드 예약 작업(예전 이름 routines)은 클라우드에서 돌아가므로 내 컴퓨터가 꺼져 있어도 실행됩니다. 웹, 데스크톱 앱, 또는 CLI의 /schedule 명령으로 만들 수 있습니다. 데스크톱 예약 작업은 내 컴퓨터에서 돌아가므로 내 컴퓨터의 파일과 도구를 바로 쓸 수 있습니다. 그 대신 실행 시각에 컴퓨터가 켜져 있어야 합니다. 작업에 필요한 자료가 어디에 있는지를 보고 둘 중 하나를 고르면 됩니다.
