---
id: ai-tools-1617
domain: ai-tools
claim: 클로드 코드에서 빠른 모드(/fast)를 켜 둔 채 새 대화를 열면 오퍼스 5.6이 아니라 5.5가 빠른 모드 요금으로 돌 수 있으므로,
  5.6을 쓰려면 /fast를 끄고 모델을 확인해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/fast-mode
  author: Anthropic
  seen: '2027-01-01'
  quote: it runs at standard speed, even though `/fast` shows **ON**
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
- 빠른모드
- 오퍼스5.6
- 비용
verified_by: 공식 출처
---
구독 요금제를 포함한 Anthropic API에서는 오퍼스 5.6의 빠른 모드가 아직 일반 제공되지 않습니다. 그래서 빠른 모드를 켜 두면 기본 모델이 오퍼스 5.6이어도 터미널과 VS Code의 새 대화는 오퍼스 5.5로 시작하고, 요금도 빠른 모드 단가로 나갑니다. 반대로 오퍼스 5.6을 직접 고르면 /fast에 ON이라고 떠도 보통 속도로 돕니다. 5.6으로 일하려면 /fast를 끄고 /model에서 오퍼스 5.6이 선택됐는지 확인하세요. 속도가 더 급하면 /model claude-opus-5-5로 바꿔 쓰면 됩니다. 구독 요금제의 빠른 모드 비용은 요금제 사용량이 남아 있어도 사용 크레딧에서 빠집니다.
