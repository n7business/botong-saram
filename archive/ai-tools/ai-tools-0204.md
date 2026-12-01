---
id: ai-tools-0204
domain: ai-tools
claim: AI가 반드시 지켜야 할 규칙이나 두 번 지적한 문제는 CLAUDE.md·메모리 같은 문서에 부탁하지 말고 퍼미션·훅·타입·린트·CI·테스트처럼
  강제력 있는 장치로 자동으로 막아야 한다.
status: verified
evidence: consensus
confidence: 0.65
sources:
- url: https://yozm.wishket.com/magazine/detail/4027/
  author: 이정민
  seen: '2026-11-06'
  quote: 그리고 가능한 가장 높은 층에서 막습니다.
  source: 요즘IT
- url: https://www.youtube.com/watch?v=3JCgiVYlLFo
  author: 노마드 코더 Nomad Coders
  seen: '2026-11-07'
  quote: 모델은 마크다운 지시는 무시할 수 있어도 실패한 lint 명령은 무시할 수 없다.
  source: 노마드 코더 Nomad Coders
- url: https://www.youtube.com/watch?v=6cr4PeilKJk
  author: 짐코딩
  seen: '2026-11-06'
  quote: 클로드 MD가 부탁이라면 훅은 강제예요.
  source: 짐코딩 (@gymcoding)
- url: https://www.youtube.com/watch?v=8RxtwS94ahw
  author: 한범 (서울대 교수)
  seen: '2026-11-07'
  quote: 이 설정은 클로드가 기계적으로 따르는 규칙입니다.
  source: 서울대 한범 교수의 AI 바이브코딩 (@ProfHanBuhm)
first_seen: '2026-11-06'
last_confirmed: '2026-11-07'
review_by: '2027-01-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 린트
- CI
- 반복실수
mentions: 4
verified_by: 독립 4곳 weight 2.5
---
pstack의 correct 스킬은 최근 커밋, 되돌린 커밋, 리뷰 코멘트를 읽어 두 번 이상 나온 실수를 묶습니다. 먼저 구조로 실수를 불가능하게 만들고, 안 되면 타입·린트·CI, 그다음 테스트로 막으며, 문서는 마지막에 씁니다. 새 검사는 과거의 실제 실수에서 실패하는지 확인합니다. 스타일 가이드는 사람이 리뷰에서 지적해야만 지켜지는 가장 약한 층입니다. 코드 주석 금지 같은 개별 규칙은 그 팀의 선택이므로 그대로 따라 할 필요는 없습니다.
