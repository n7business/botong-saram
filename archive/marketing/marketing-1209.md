---
id: marketing-1209
domain: marketing
claim: 홈페이지에 없는 페이지를 열었을 때 '페이지가 없습니다'라는 문구만 띄우고 200 OK로 응답하거나 오류 페이지로 redirect하지
  말고, 404 Not Found 응답 코드를 그대로 돌려줘야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: “페이지가 없습니다”라는 내용만 출력하고 HTTP 200 OK return 하지 말아 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-02-03'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- '404'
- 오류페이지
- HTTP응답코드
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1384
---
오류 페이지는 사람뿐 아니라 검색로봇 같은 프로그램도 이해할 수 있게 의미 있는 HTTP 응답 코드를 유지해야 합니다. 없는 페이지는 404, 권한이 없는 페이지는 403, 서버 과부하는 503으로 응답하고, 이때도 안내 문구만 띄운 채 200 OK를 돌려주면 안 됩니다. 방문자에게는 사이트에 맞춘 친절한 오류 안내 화면을 보여 주되, 응답 코드는 그대로 두세요. 홈페이지 빌더나 제작업체에 오류 페이지의 응답 코드를 확인해 달라고 요청하면 됩니다.
