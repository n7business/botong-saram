---
id: marketing-1772
domain: marketing
claim: 홈페이지에서 없어진 페이지는 안내 문구만 띄우고 정상(200) 응답을 보내거나 오류 페이지로 넘기지 말고, 404 응답 코드를 그대로
  돌려주게 해야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2027-01-01'
  quote: 404 오류 페이지는 404 Not Found HTTP response 하게 만들어 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-03-02'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- '404'
- 오류페이지
- 홈페이지
verified_by: 공식 출처
---
화면에 '페이지가 없습니다'라고 나와도 서버가 정상(200 OK) 신호를 보내면, 검색로봇 같은 프로그램은 오류 페이지인지 알기 어렵습니다. 없는 페이지는 404, 권한이 없는 페이지는 403, 서버 과부하는 503 응답을 유지하도록 제작업체에 요청하세요. 없는 주소를 별도의 오류 페이지로 redirect하는 방식도 피해야 합니다. 방문자를 위한 맞춤 안내 화면은 만들어도 되지만, 응답 코드는 그대로 두어야 합니다. 삭제한 것이 아니라 주소만 바뀐 페이지라면 404 대신 새 주소로 301 redirect를 거세요.
