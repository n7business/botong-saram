---
id: ai-tools-1457
domain: ai-tools
claim: 클로드에 사이트 비밀번호를 저장할 때 내 확인 없이 로그인되는 것을 원하지 않는다면 '항상 허용' 대신 기본값인 '매번 묻기'를 유지해야
  한다.
status: candidate
evidence: policy
confidence: 0.7
sources:
- url: https://www.gpters.org/news/post/클로드-로그인-저장-미국-베타-항상-허용해도-예약-작업은-왜-승인을-요청할까-mxzwojyr
  author: 지피터스 글쓰는 지글
  seen: '2026-12-24'
  quote: 이때는 앤트로픽이 비밀번호를 풀 수 있는 암호화 키를 보관해요.
  source: 지피터스 GPTers
first_seen: '2026-12-24'
last_confirmed: '2026-12-24'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드
- 비밀번호
- 보안
- 패스키
---
'매번 묻기'는 비밀번호를 사용자의 패스키로만 풀 수 있게 잠그며, 앤트로픽은 이 잠금을 풀 열쇠를 갖고 있지 않습니다. '항상 허용'을 고르면 앤트로픽이 암호화 키를 보관하고, 클로드가 확인을 기다리지 않고 로그인해 그 계정으로 할 수 있는 일을 처리할 수 있습니다. 대신 '매번 묻기'에서는 예약 작업도 새로 로그인할 때마다 사용자가 직접 승인해야 합니다. 한 번만 쓸 계정은 저장하지 않고 로그인하는 'Sign in without saving'을 고르면 됩니다. 2026년 12월 23일 기준 미국에서만 제공되는 베타 기능입니다.
