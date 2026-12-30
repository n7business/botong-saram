---
id: ai-tools-1542
domain: ai-tools
claim: 클로드 코드의 /goal로 자리를 비운 사이 일을 맡길 때는 '좋은 결과'가 아니라 '5개 제품마다 6개 항목을 빠짐없이 채운다'처럼
  다 됐는지 글로 확인되는 완료 조건을 적어야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4130/
  author: 개발자H
  seen: '2026-12-30'
  quote: 좋은지를 묻지 않고, 정해 둔 칸이 다 찼는지를 묻는 겁니다.
  source: 요즘IT
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드 코드
- /goal
- 완료 조건
- 자동화
---
/goal은 적어 둔 조건이 채워질 때까지 클로드가 스스로 작업을 이어 가는 기능입니다. 끝났는지는 별도의 평가 모델이 대화에 드러난 내용만 보고 판정하므로, '좋은 기획안'처럼 취향이 갈리는 조건은 채점할 수 없습니다. 조사할 대상 수와 항목 수를 정하고, 빈칸이 없는지와 칸마다 출처가 있는지 검사한 결과를 대화에 보여 달라고 적으세요. 조건은 4,000자까지만 쓸 수 있으니 긴 지시는 파일에 따로 두고 조건은 짧게 남기세요. 화면 잠김이나 연결 끊김처럼 멈춰야 할 상황과 AI가 결정하지 말아야 할 것도 함께 적어야 헛도는 일을 줄일 수 있습니다.
