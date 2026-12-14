---
id: marketing-1594
domain: marketing
claim: 홈페이지에 없는 주소로 들어왔을 때 '페이지가 없습니다'만 띄우고 200 OK를 돌려주거나 오류 페이지로 redirect하지 말고, 404
  Not Found 응답 코드를 그대로 돌려줘야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: “페이지가 없습니다”라는 내용만 출력하고 HTTP 200 OK return 하지 말아 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- 홈페이지
- '404'
- HTTP응답코드
verified_by: 공식 출처
mentions: 1
---
네이버는 오류 페이지도 HTTP 규약에 맞는 응답 코드를 유지하라고 안내합니다. 없는 페이지는 404, 권한이 없는 페이지는 403, 서버 과부하는 503으로 응답해야 검색로봇 같은 소프트웨어가 상황을 제대로 알아듣습니다. 방문자에게 보여 줄 안내 화면은 사이트에 맞게 꾸며도 되지만, 내용만 오류 안내로 바꾸고 응답 코드를 200 OK로 돌려주면 안 됩니다. 홈페이지 제작업체에 맡겼다면 오류 페이지의 응답 코드가 어떻게 설정됐는지 한 번 확인해 달라고 요청하세요.
