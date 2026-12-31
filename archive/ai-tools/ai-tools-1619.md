---
id: ai-tools-1619
domain: ai-tools
claim: 클로드 코드 에이전트 뷰에서 세션이 권한 승인을 기다리고 있다면 미리보기 창에 답장을 적어도 승인되지 않으므로, 그 세션을 열어 직접
  답해야 한다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2027-01-01'
  quote: replying doesn't answer it
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 에이전트뷰
- 권한승인
- 백그라운드
verified_by: 공식 출처
---
에이전트 뷰(claude agents)에서 스페이스바를 누르면 미리보기 창이 열리고, 클로드의 일반 질문에는 여기서 바로 답할 수 있습니다. 하지만 권한 승인 창이나 샌드박스 확인 창은 답장으로 처리되지 않습니다. 이때는 입력칸을 비운 상태에서 오른쪽 화살표를 눌러 세션을 연 뒤 승인하거나 거절하세요. '진행해'라고 답장만 보내고 자리를 비우면 작업이 계속 멈춰 있을 수 있습니다. 내 답을 기다리는 세션만 보려면 입력칸에 s:blocked를 치면 됩니다.
