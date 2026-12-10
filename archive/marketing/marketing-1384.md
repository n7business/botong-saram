---
id: marketing-1384
domain: marketing
claim: 홈페이지에 없는 페이지를 열었을 때 '페이지가 없습니다'라는 문구만 띄우고 HTTP 200 OK를 돌려주거나 오류 페이지로 redirect하지
  말고, 404 Not Found 응답 코드를 그대로 돌려주어야 네이버 검색로봇이 제대로 이해합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 404 오류 페이지는 404 Not Found HTTP response 하게 만들어 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-02-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 오류페이지
- '404'
- 홈페이지
verified_by: 공식 출처
mentions: 1
---
주소가 틀렸거나 지워진 페이지에 들어오면 서버는 404 Not Found 응답을 돌려주어야 합니다. 화면에 '페이지가 없습니다'라고만 띄우고 정상 응답(200 OK)을 보내거나, 별도 오류 페이지로 redirect하는 방식은 네이버가 권하지 않습니다. 권한이 없는 페이지는 403, 서버 과부하는 503처럼 상황에 맞는 코드를 쓰는 것이 원칙입니다. 손님에게 친절하게 안내하는 맞춤 오류 페이지를 만들어도 되지만, 그때도 응답 코드는 404·403·503을 유지해야 합니다. 홈페이지 제작업체에 오류 페이지가 어떤 응답 코드를 돌려주는지 확인해 달라고 요청하세요.
