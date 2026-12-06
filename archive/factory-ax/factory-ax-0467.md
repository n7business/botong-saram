---
id: factory-ax-0467
domain: factory-ax
claim: 나사바이트와 G32로 널링이나 나사를 깎는 가공업체는 G97로 회전수를 고정해야 하고, 패스마다 G4로 잠깐 멈춰 회전과 진동이 안정된
  뒤 다음 패스를 시작하는 편이 낫다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=FBwky4fMvLo
  author: 오군아
  seen: '2026-12-07'
  quote: 나사 피치를 일정하게 유지하려면 G97 필수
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
- G97
- G32
- 나사가공
- 가공조건
---
G32 나사 절삭에서 피치를 일정하게 유지하려면 주속 일정 제어가 아니라 G97로 회전수를 고정해야 한다. 영상에서는 G50 S1500으로 최고 회전수를 제한하고 G97 S50 M3으로 50RPM에 고정했다. 위치를 잡은 뒤와 매 패스가 끝난 뒤에는 G4 U0.5로 0.5초 멈춰 진동과 회전이 안정되기를 기다린다. 회전수와 정지 시간은 영상 시연값이므로 소재와 기계에 맞게 조정해야 한다.
