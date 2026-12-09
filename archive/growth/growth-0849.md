---
id: growth-0849
domain: growth
claim: 아이폰 앱을 처음 앱스토어에 낼 때 기본 설정이 아이폰·아이패드 겸용이라 아이패드 스크린샷이 없으면 제출할 수 없으므로, 아이패드 화면을
  따로 만들 여유가 없다면 빌드 설정을 아이폰 전용으로 바꿔 올려야 한다고 최사무엘은 전한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://disquiet.io/products/ec1707e7-a460-4700-ae8d-21b7fa240a9e
  author: 최사무엘
  seen: '2026-12-10'
  quote: 아이패드 스크린샷이 없으면 제출이 안 되더라고요.
  source: 디스콰이엇
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 앱스토어
- 앱출시
- 심사
- 1인개발
---
Flutter 같은 도구로 만든 앱은 기본 설정이 아이폰·아이패드 겸용인 경우가 많습니다. 이 상태로 제출하면 아이패드 스크린샷이 없다는 이유로 제출이 막힙니다. 아이패드 화면까지 준비할 여유가 없다면 Xcode에서 대상 기기를 아이폰 전용으로 바꾼 뒤 새 빌드를 올리면 됩니다. 빌드를 올릴 때 오는 'SDK version issue' 메일은 반려가 아니라 앞으로 새 Xcode로 빌드하라는 예고일 수 있으니, 메일 내용을 끝까지 읽고 판단하세요.
