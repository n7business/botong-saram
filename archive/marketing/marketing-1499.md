---
id: marketing-1499
domain: marketing
claim: 홈페이지의 없는 페이지에 '페이지가 없습니다'라는 문구만 띄우고 정상 응답(200 OK)을 돌려주면 안 되며, 404 Not Found
  같은 실제 오류 응답 코드를 돌려줘야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: “페이지가 없습니다”라는 내용만 출력하고 HTTP 200 OK return 하지 말아 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-02-10'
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
verified_by: 공식 출처
merged_into: marketing-1594
---
없는 주소나 옛 주소로 들어온 방문자에게 보여 주는 오류 안내 페이지는 서버 응답 코드도 그 상황에 맞게 보내야 합니다. 자료가 없으면 404, 권한이 없으면 403, 서버 과부하면 503을 보내야 합니다. 화면에는 '페이지가 없습니다'라고 나오는데 응답이 200 OK이거나, 오류 페이지 주소로 redirect시키는 방식은 쓰지 말아야 합니다. 방문자에게는 사이트에 맞춘 오류 안내 페이지를 보여 주되 응답 코드는 그대로 유지하면 됩니다. 응답 코드 설정은 홈페이지 제작업체나 기술담당자에게 확인을 요청하세요.
