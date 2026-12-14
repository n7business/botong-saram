---
id: marketing-1601
domain: marketing
claim: 홈페이지 메뉴나 페이지 링크를 자바스크립트 onClick 함수로만 만들거나 자바스크립트로 redirect하면 네이버 검색로봇이 이동할
  주소를 알 수 없고 스팸처럼 저평가될 수도 있으므로, 링크는 <a href> 표준 태그로, redirect는 HTTP redirect로 만들어야
  합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 대상 링크가 자바스크립트 함수로만 표현되어 있어서 검색로봇은 해당 링크의 정확한 URL을 파악할 수 없음
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 양질의 좋은 페이지임에도 스팸 문서 처리 과정에서 불필요하게 중요도가 낮은 것으로 저평가를 받을 수도 있습니다.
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
- 자바스크립트
- 내부링크
- redirect
verified_by: 공식 출처
mentions: 2
---
링크가 자바스크립트 함수로만 표현돼 있으면 검색로봇이 정확한 URL을 파악하지 못해 그 뒤의 내부 페이지를 찾아가지 못합니다. 검색에 잡히는 문서 수가 적은 원인이 될 수 있습니다. 또 redirect 정보를 숨기는 자바스크립트 redirect는 주로 스팸 문서에서 많이 발견돼, 좋은 페이지도 중요도가 낮게 평가될 수 있습니다. 메뉴·내부 링크는 <a href="주소"> 형태로 만들고, 페이지 이동은 서버의 HTTP redirect를 쓰세요(불가피하면 meta refresh는 네이버가 인식합니다).
