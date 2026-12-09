---
id: ai-tools-1146
domain: ai-tools
claim: AI가 만든 앱 기능 중 광고 보상처럼 실제 휴대폰에서만 돌아가는 기능은 내 컴퓨터에서 검증을 통과해도 '완료'가 아니라 '코드 완료/실기기
  미검증'으로 적어 두고, 출시 전에 실제 기기에서 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4079/
  author: 개발자H
  seen: '2026-12-10'
  quote: 로컬 검증이 통과한 것도 광고 코드가 아예 돌지 않아서였어요.
  source: 요즘IT
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 앱개발
- 실기기테스트
- 보상형광고
- 클로드코드
- 검증
---
화자는 클로드 코드로 보상형 광고 두 곳을 구현했고 로컬 검증도 통과했습니다. 그런데 그중 하나는 광고만 띄우고 보상을 전혀 주지 않았습니다. 로컬 브라우저에서는 광고 코드가 아예 실행되지 않아서 검증을 통과한 것이었습니다. 광고를 보여 주고 보상을 주지 않으면 앱인토스 출시 체크리스트의 다크패턴 조항에 걸립니다. 화자는 출시 직전 실기기 테스트에서 화면 노치 영역 침범과 공유 링크 누락 등 3건을 더 찾았습니다. 만들기 전에 테스트 환경별로 확인할 수 없는 항목을 목록으로 적어 두세요.
