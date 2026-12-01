---
id: ai-tools-0941
domain: ai-tools
claim: AI로 웹서비스를 만들 때는 외부 3D 모델이나 음원 파일 URL을 가져다 쓰지 말라고 프롬프트에 적어야 한다. AI가 가져온 외부 파일은
  404 오류나 저작권 문제를 자주 일으킨다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/vibe-coding/post/바이브코딩-gemini-antigravity로-3d-실시간-온라인-서재-만들고-배포한-과정-프롬프트-전략디버-mx4prigo
  author: blackowlpipi
  seen: '2026-12-02'
  quote: AI가 외부 모델이나 음원 URL을 가져오면 404 에러나 저작권 문제가 자주 생깁니다.
  source: 지피터스 GPTers
first_seen: '2026-12-02'
last_confirmed: '2026-12-02'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 저작권
- 외부에셋
- 프롬프트제약
---
AI 코딩 도구는 그림·3D 모델·음원이 필요하면 인터넷의 외부 파일 주소를 임의로 끌어다 쓰는 일이 많습니다. 이런 주소는 나중에 사라져 404 오류가 나거나, 저작권이 확인되지 않은 소재일 수 있습니다. 프롬프트에 '외부 에셋(.glb, .mp3 등) 사용 금지'를 적고, 도형은 코드로 그리고 소리는 코드로 합성하는 식으로 대안을 함께 지정합니다. 화자는 이렇게 해서 에셋 오류 0건으로 끝냈습니다. 직접 쓸 소재가 있다면 저작권을 확인한 파일을 내 프로젝트 안에 넣어 두고 그것만 쓰게 합니다.
