---
id: ai-tools-1174
domain: ai-tools
claim: 클로드 구독 요금제에서 클로드 코드의 빠른 모드(/fast)를 켜면 요금제 한도가 남아 있어도 추가 사용량(Usage credits)에서
  바로 돈이 빠지므로, 속도가 꼭 필요한 순간에만 켜고 끝나면 꺼야 한다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://code.claude.com/docs/en/fast-mode
  author: Anthropic
  seen: '2026-12-11'
  quote: Fast mode usage draws directly from usage credits, even if you have remaining
    usage on your plan.
  source: Claude Code 릴리스 노트 (CHANGELOG)
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-11'
  quote: Added a notice for subscribers that fast mode draws from usage credits
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- fast-mode
- 요금
- usage-credits
verified_by: 공식 출처
---
빠른 모드는 같은 모델을 최대 2.5배 빠르게 돌리는 대신 토큰당 요금이 더 비싸다. Pro·Max·Ultra·Team·Enterprise 구독에서는 빠른 모드가 구독 한도에 포함되지 않고 추가 사용량(Usage credits)으로만 결제된다. 그래서 추가 사용량을 켜 두지 않으면 아예 쓸 수 없다. 2.1.345부터는 빠른 모드가 켜져 있으면 시작할 때와 /fast 화면에서 이 점을 알려 준다. 쓴 금액은 claude.ai의 Settings > Usage에 있는 Usage credits 항목에서 볼 수 있지만, 빠른 모드 몫만 따로 나오지는 않으므로 월 지출 한도를 걸어 두는 편이 안전하다.
