---
id: ai-tools-1139
domain: ai-tools
claim: AI가 만든 요금·할인 구간 규칙은 가장 높은 구간에 해당하는 값으로도 시험해야 한다. 조건을 위에서부터 차례로 검사하므로, 순서가 잘못되면
  윗 구간 고객이 아래 구간 요금을 받게 된다.
status: candidate
evidence: consensus
confidence: 0.7
sources:
- url: https://www.youtube.com/watch?v=KGFieLeRa_8
  author: 양실장 (양실장의 바이브코딩대학)
  seen: '2026-12-10'
  quote: 중간에 참이 나오면 그다음은 보지 않는다. 그래서 조건 순서가 중요하다.
  source: 양실장의 바이브코딩대학 (@VibecodingUniversity)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 검증
- 조건문
- 요금구간
---
조건문은 위에서부터 차례로 검사하다가 맞는 조건이 나오면 나머지는 보지 않는다. 예를 들어 '8살부터 1,000원, 14살부터 2,000원'인데 8살 이상 조건을 14살 이상 조건보다 위에 두면, 15살도 1,000원으로 계산된다. 회원 등급, 수량 할인, 나이별 요금처럼 구간이 여러 개인 규칙은 구간마다 대표값을 하나씩 넣어 결과를 확인해야 한다. 틀렸다면 범위가 좁은 조건(더 높은 기준)을 위로 올리도록 고치게 하면 된다.
