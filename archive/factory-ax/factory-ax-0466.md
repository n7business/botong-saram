---
id: factory-ax-0466
domain: factory-ax
claim: CNC 선반에서 널링 공구로 눌러 가공하면 부하가 커 작업을 꺼리게 되는 가공업체는, 나사바이트와 G32 매크로로 시작 각도(Q값)를
  조금씩 바꿔 가며 여러 번 나사를 깎는 방식으로 널링을 대신할 수 있다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.youtube.com/watch?v=FBwky4fMvLo
  author: 오군아
  seen: '2026-12-07'
  quote: CNC 선반에서는 널링만 칠 줄 알면 졸업해도 된다.
  source: 오군아 (@오군아)
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- CNC선반
- 널링
- G32
- 매크로
- 나사바이트
---
범용 선반처럼 널링 공구로 누르는 방식은 NC 선반에 부하가 많이 걸려 현장에서 피하는 경우가 많다. 대신 나사바이트로 G32 나사 절삭을 반복하면서, 매 회 시작 각도(Q값, 0.001도 단위, 소수점 없이 입력)를 일정하게 더하는 매크로를 쓰면 일자 널링 무늬를 낼 수 있다. 영상 예시는 알루미늄 32파이 봉재를 리드 100mm(F100.)로 Z25.에서 Z-15.까지 깎고, X로 빠지지 않고 Z25.로 돌아온 뒤 각도를 4도(4000)씩 더해 360도가 될 때까지 반복한다. 한 사람이 시연한 방법이므로 우리 소재와 기계에 맞는지 시험 가공으로 먼저 확인해야 한다.
