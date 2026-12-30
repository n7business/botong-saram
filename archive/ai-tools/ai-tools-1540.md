---
id: ai-tools-1540
domain: ai-tools
claim: 클로드 코드 자동 모드(auto mode)로 업무를 돌린다면 2027년 2월 16일(한국 시각 17일 오전 3시) 전에 쓰는 컴퓨터마다
  v2.1.345 이상으로 업데이트해야 작업이 확인창이나 거부로 멈추는 일을 막을 수 있다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/auto-mode-classifier-billing
  author: Anthropic
  seen: '2026-12-30'
  quote: To keep auto mode's checks, follow these steps before February 16, 2027
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 자동모드
- 업데이트
- 기한
- 자동화
verified_by: 공식 출처
---
자동 모드의 안전 검사 방식이 2027년 2월 16일 18시(UTC)에 바뀝니다. 그 뒤로 v2.1.345보다 낮은 버전에서는 승인 창이 뜨거나, 동작이 거부되거나, 요청 오류가 날 수 있습니다. 사무실 컴퓨터와 자동 실행용 컴퓨터에서 각각 claude --version을 확인하세요. 회사 게이트웨이나 프록시를 거쳐 쓴다면 업데이트만으로 부족할 수 있으니, 관리자나 업체에 서버 안전 검사가 통과되는지 확인을 요청해야 합니다. claude -p처럼 사람 없이 돌리는 작업은 묻지 않고 거부될 수 있으므로 미리 시험해 보세요.
