---
id: ai-tools-1394
domain: ai-tools
claim: AI에게 점검 목록을 쓰게 할 때는 점검하는 사람이 직접 만들 수 있는 상황만 넣게 하고, 서버 오류처럼 일부러 만들 수 없는 상황은
  개발자 확인 목록으로 따로 빼야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://yozm.wishket.com/magazine/detail/4094/
  author: 하치
  seen: '2026-12-19'
  quote: QA가 직접 만들어 확인할 수 있는 항목만 시나리오에 남기고
  source: 요즘IT
first_seen: '2026-12-19'
last_confirmed: '2026-12-19'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 테스트
- QA
- 업무 지시
---
AI는 코드에 있는 경우를 빠짐없이 챙기려고, 언제 일어날지 모르는 상황까지 '만나면 확인'이라고 달아 목록에 넣는다. 점검하는 사람은 그런 항목에 통과도 실패도 적을 수 없어, 결국 '확인이 어려움'이라는 막힘 기록만 남는다. 목록에 남긴 항목마다 그 상황을 직접 만드는 방법(무엇을 어떻게 만들고 언제 누르는지)도 함께 적게 해야 한다.
