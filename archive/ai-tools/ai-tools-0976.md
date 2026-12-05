---
id: ai-tools-0976
domain: ai-tools
claim: AI 영상 도구에 참조 이미지를 쓸 때는 대화창에 이미지를 올리는 것으로 끝내지 말고, 도구의 업로드 기능으로 직접 올려 참조로 걸었는지
  확인한 뒤 생성해야 한다. 저가 모델은 참조 이미지를 무시할 수 있으므로 참조를 받는 모델인지도 먼저 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://yozm.wishket.com/magazine/detail/4071/
  author: 송지하
  seen: '2026-12-05'
  quote: 대화창에 올린 이미지가 영상 생성 도구까지 전달되지 않는다는 걸 몰랐던 겁니다.
  source: 요즘IT
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI영상
- 참조이미지
- Higgsfield
- 크레딧낭비
---
화자는 캐릭터 이미지를 대화창에만 올리고 첫 장면을 생성했다. 그런데 이미지가 영상 생성 도구까지 전달되지 않아 텍스트 프롬프트만으로 전혀 다른 로봇이 나왔고, 25크레딧(2천 원 남짓)을 날렸다. 업로드 위젯으로 도구 쪽에 이미지를 직접 올리고 그 식별자를 참조로 걸자 해결됐다. 모델에 따라서는 참조 이미지를 아예 받지 못하며, 저가 모델로 돌리면 참조가 무시된다. 실패는 결과가 나온 뒤에야 알 수 있으므로, 처음 한 컷으로 참조가 반영되는 조합인지 확인한 뒤 본 작업에 들어가야 한다.
