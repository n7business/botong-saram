---
id: ai-tools-1292
domain: ai-tools
claim: 클로드 코드 에이전트 뷰로 작업 여러 개를 백그라운드에서 동시에 돌리면 구독 사용량이 그 수만큼 빨리 줄어든다. 에이전트 10개를 돌리면
  대략 10배 빠르게 줄어들므로, 사용 한도를 감안해 동시에 돌릴 개수를 정해야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2026-12-15'
  quote: running ten agents in parallel uses quota roughly ten times as fast as running
    one.
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- agent-view
- usage-limit
- background
verified_by: 공식 출처
---
에이전트 뷰(claude agents)에서 띄운 백그라운드 세션은 하나하나가 직접 대화하는 세션과 똑같이 구독 사용량을 씁니다. 그래서 10개를 동시에 돌리면 하나만 돌릴 때보다 사용량이 대략 10배 빨리 줄어듭니다. Pro·Max 요금제라면 정해진 시간 동안 쓸 수 있는 사용 한도에 금방 걸릴 수 있습니다. 급한 일 몇 개만 동시에 돌리고 나머지는 순서대로 맡기세요. 에이전트 뷰는 아직 미리보기 단계 기능입니다.
