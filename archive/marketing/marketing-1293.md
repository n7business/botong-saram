---
id: marketing-1293
domain: marketing
claim: 홈페이지에 없는 페이지를 열었을 때는 서버가 실제로 404 응답 코드를 돌려줘야 하며, '페이지가 없습니다'라는 문구만 띄우고 200
  OK로 응답하거나 오류 페이지로 redirect하면 안 됩니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-07'
  quote: “페이지가 없습니다”라는 내용만 출력하고 HTTP 200 OK return 하지 말아 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 홈페이지
- '404'
- 오류페이지
merged_into: marketing-1209
---
없는 주소로 들어온 손님에게는 안내용 오류 페이지를 보여 주되, 서버 응답 코드는 404 Not Found로 유지해야 합니다. 화면에 '페이지가 없습니다'만 띄우고 200 OK를 돌려주면 검색로봇은 그 페이지가 정상 페이지라고 잘못 판단할 수 있습니다. 모든 오류를 하나의 오류 페이지로 redirect하는 방식도 쓰지 말아야 합니다. 권한이 없는 페이지는 403, 서버 과부하는 503처럼 상황에 맞는 코드를 써야 합니다. 홈페이지 제작업체에 '오류 페이지가 실제로 404 코드를 돌려주는지' 확인을 요청하세요.
