---
id: ai-tools-1584
domain: ai-tools
claim: 클로드 코드가 객관식 질문을 띄운 채 자리를 비운 동안 멈춰 있는 것이 문제라면 /config에서 질문 자동 진행 시간을 정할 수 있지만,
  꼭 내가 결정해야 하는 일이 있으면 켜지 말아야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/tools-reference
  author: Anthropic
  seen: '2026-12-31'
  quote: Questions stay open until you answer them.
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설정
- 자리비움
- 승인
verified_by: 공식 출처
---
클로드 코드의 객관식 질문은 기본적으로 답할 때까지 기다립니다. /config의 'Question auto-continue timeout'에서 60초·5분·10분 중 하나를 고르면, 그 시간 동안 입력이 없을 때 질문 창이 닫히고 클로드가 스스로 판단해 계속합니다. 이미 골라 둔 선택지가 있으면 그대로 제출됩니다. 금액이나 발송 대상처럼 직접 정해야 하는 일이 섞여 있다면 기본값대로 두는 편이 안전합니다. 터미널 창이 선택된 상태로 인식되는 동안에는 시간이 줄지 않습니다. 백그라운드 세션이나 리모트 컨트롤에 연결된 세션의 질문에는 이 설정이 적용되지 않아 답할 때까지 기다립니다.
