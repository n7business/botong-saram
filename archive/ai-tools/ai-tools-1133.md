---
id: ai-tools-1133
domain: ai-tools
claim: 클로드 코드의 '/loop'는 지금 열린 CLI 세션 안에서만 같은 요청을 반복하므로, 세션을 닫은 뒤에도 돌아가야 하는 정기 작업에는
  쓰지 말고 클라우드 예약 작업이나 데스크톱 예약 작업을 써야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: repeats a prompt within a CLI session for quick polling
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-09'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- loop
- 예약작업
- 자동화
verified_by: 공식 출처
---
'/loop'는 현재 CLI 세션 안에서 같은 요청을 되풀이하는 기능입니다. 공식 문서는 '빠른 상태 확인(polling)'용이라고 설명합니다. 배포가 끝났는지 몇 분마다 확인하는 정도의 짧은 감시에 맞습니다. 매일 아침 점검처럼 계속 돌아가야 하는 일은 예약 작업으로 걸어야 합니다. 컴퓨터가 꺼져도 돌아가야 하면 클라우드 예약 작업을, 내 컴퓨터의 파일을 써야 하면 데스크톱 예약 작업을 고르면 됩니다.
