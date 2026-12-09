---
id: ai-tools-1147
domain: ai-tools
claim: 토스 미니앱의 행동 데이터를 콘솔에서 보려면 스테이지 번호 같은 구분값을 이벤트 이름에 넣어야 한다. 콘솔은 이벤트를 이름으로만 세고
  파라미터 값별 횟수는 집계하지 않는다.
status: verified
evidence: observed
confidence: 0.65
sources:
- url: https://yozm.wishket.com/magazine/detail/4079/
  author: 개발자H
  seen: '2026-12-10'
  quote: 실제 콘솔은 이벤트를 이름으로만 셌습니다.
  source: 요즘IT
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-09'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 토스미니앱
- 이벤트분석
- 앱인토스
- 데이터계측
verified_by: 실무자 실측(단일 출처)
---
로그 가이드만 보면 파라미터 값별 현황을 볼 수 있을 것 같지만, 실제 콘솔은 이벤트 이름으로만 셌습니다. 토스 측 공식 답변도 파라미터 값별 집계는 현재 지원하지 않는다는 내용이었습니다. 그러니 알고 싶은 구분은 이벤트 이름에 넣고, 파라미터는 원본 기록용으로 같이 보내세요. 화자의 경우 같은 순간에 연달아 보낸 두 이벤트 중 두 번째가 사라졌습니다. 이벤트는 한 곳에 모아 하나씩 차례로 보내고, 몇 판을 돌린 뒤 콘솔 숫자를 직접 대조해야 합니다.
