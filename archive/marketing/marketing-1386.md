---
id: marketing-1386
domain: marketing
claim: 자바스크립트로 redirect하거나 링크를 자바스크립트 함수로만 걸면 네이버 검색로봇이 이동할 주소를 알기 어렵고, 스팸 문서처럼 보여
  좋은 페이지도 낮게 평가받을 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 자바스크립트를 이용한 redirect 처리는 자제해 주세요.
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
- 자바스크립트
- redirect
- 링크
verified_by: 공식 출처
merged_into: marketing-1298
---
location.href 같은 자바스크립트로 다른 주소로 넘기면 검색로봇이 어디로 이동하는지 파악하기 어렵습니다. redirect 정보를 숨기는 페이지는 스팸 문서에서 많이 보이는 형태라서, 양질의 페이지도 스팸 처리 과정에서 중요도가 낮게 평가될 수 있습니다. 메뉴·게시글 링크를 onClick 같은 자바스크립트 함수로만 만들어도 검색로봇이 그 뒤의 페이지를 찾아가지 못합니다. redirect는 HTTP 방식으로 하고, 링크는 <a href="주소"> 같은 표준 형식으로 걸어 달라고 제작업체에 요청하세요.
