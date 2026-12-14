---
id: marketing-1506
domain: marketing
claim: 페이지 이동이나 내부 링크를 자바스크립트로만 처리하면 네이버가 이동할 주소를 알아보지 못하고, 좋은 페이지도 스팸으로 저평가될 수 있으므로,
  redirect는 HTTP redirect로, 링크는 <a href> 표준 링크로 만들어야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: 양질의 좋은 페이지임에도 스팸 문서 처리 과정에서 불필요하게 중요도가 낮은 것으로 저평가를 받을 수도 있습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: 대상 링크가 자바스크립트 함수로만 표현되어 있어서 검색로봇은 해당 링크의 정확한 URL을 파악할 수 없음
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
- 자바스크립트
- redirect
- 내부링크
verified_by: 공식 출처
merged_into: marketing-1601
---
location.href 같은 자바스크립트 redirect는 검색로봇이 어느 주소로 가는지 파악하기 어렵습니다. redirect 정보를 숨기는 형태는 스팸 문서에서 많이 보여서 정상 페이지도 중요도가 낮게 평가될 수 있습니다. onClick 함수로만 만든 링크도 로봇이 정확한 URL을 알 수 없어 사이트 안의 다른 페이지를 찾아가지 못합니다. redirect는 서버의 HTTP redirect(301/302)로 걸고, 메뉴와 내부 링크는 <a href="전체주소"> 형태로 만들도록 제작업체에 요청하세요.
