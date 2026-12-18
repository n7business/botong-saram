---
id: ai-tools-1392
domain: ai-tools
claim: AI에게 코드를 보고 점검 목록(테스트 시나리오)의 '이렇게 보이면 정상' 기준을 쓰게 했다면, 그 기준을 사람이 실제 화면과 맞춰 한
  번 더 확인해야 한다. 코드에 버그가 있으면 AI는 그 버그를 정상이라고 적는다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://yozm.wishket.com/magazine/detail/4094/
  author: 하치
  seen: '2026-12-19'
  quote: 코드에 버그가 있으면 에이전트는 그 버그를 “정상”이라고 적습니다
  source: 요즘IT
first_seen: '2026-12-19'
last_confirmed: '2026-12-19'
review_by: '2027-01-18'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 테스트
- QA
- 클로드 코드
- 검수
verified_by: 실무자 실측(단일 출처)
---
AI는 코드에 구현된 그대로를 정상 기준으로 쓴다. 그래서 버그나 불편한 동작도 정상으로 적힐 수 있고, 주석에만 있고 실제로는 동작하지 않는 기능을 정상으로 적기도 한다. 한 팀에서는 점검 전에 시나리오를 코드와 대조해 19곳을 고쳤는데도, 72개 항목 중 9건이 실제 화면과 어긋났다. 점검을 한 바퀴 돈 뒤에는 실패·막힘 기록을 모아 시나리오 쪽 오류인지 프로그램 오류인지 나누고, 어느 쪽을 고칠지는 사람이 정해야 한다.
