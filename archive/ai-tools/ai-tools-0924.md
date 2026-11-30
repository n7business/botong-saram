---
id: ai-tools-0924
domain: ai-tools
claim: AI로 만든 서비스에서 고객 신청서 같은 기능을 화면에서 지웠다면 서버의 API와 저장 함수까지 삭제해야 한다. 화면만 지우면 아무도
  쓰지 않는 개인정보 저장 창구가 계속 열려 있다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.gpters.org/vibe-coding/post/커미션-작가용-계산기를-혼자-만들면서-ios-사파리무료-한도수수료-검산에-세-번-넘어진-기록-mx2zi9zg
  author: 냥손
  seen: '2026-12-01'
  quote: 화면에서 지웠는데 엔드포인트는 남아 있어서
  source: 지피터스 GPTers
first_seen: '2026-12-01'
last_confirmed: '2026-12-01'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 보안
- 개인정보
- API
---
화자는 손님 닉네임·연락처·참고 이미지를 받던 신청서 기능을 화면에서 없앴습니다. 그런데 점검해 보니 그 신청서를 받던 서버 API가 그대로 살아 있었습니다. 이렇게 남은 API로는 누구나 계속 개인정보를 보내 저장할 수 있습니다. 기능을 지울 때는 AI에게 화면 코드뿐 아니라 그 기능의 서버 엔드포인트와 저장 함수까지 찾아 지우라고 지시하세요. 옛 주소로 들어오는 요청에는 '사라진 기능'이라는 응답(410)을 주게 해야 합니다. 쌓인 로그에는 보관 기간(예: 90일)을 정해 두는 것이 좋습니다.
