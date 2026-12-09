---
id: ai-tools-1098
domain: ai-tools
claim: 클로드 코드에서 쉬었다가 다시 대화하거나 세션을 이어 갈 때 첫 메시지가 두 번 전송돼 사용량이 두 번 차감되는 문제가 있었으므로, 사용량
  한도가 빠듯하다면 2.1.339 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-09'
  quote: occasionally being sent twice and counted twice toward usage
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 사용량
- 비용
- 2.1.339
verified_by: 공식 출처
---
2.1.339 전에는 잠시 쉰 뒤나 세션을 이어 간 뒤 보낸 첫 메시지가 가끔 두 번 전송돼 사용량에 두 번 잡혔습니다. 같은 버전에서 쉬었다가 '/btw'를 쓰면 다음 메시지에 대화 전체 비용이 다시 드는 문제도 고쳐졌습니다. 구독 한도에 자주 걸린다면 먼저 최신 버전인지 확인하세요.
