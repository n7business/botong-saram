---
id: marketing-1205
domain: marketing
claim: 홈페이지 주소를 옮기거나 페이지를 다른 주소로 보낼 때 자바스크립트로 이동시키면 네이버 검색로봇이 새 주소를 알기 어렵고 스팸으로 낮게
  평가받을 수 있으므로, 서버에서 HTTP 301 redirect로 처리해야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: 자바스크립트를 이용한 redirect 처리는 자제해 주세요.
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
- redirect
- 홈페이지
- 자바스크립트
verified_by: 공식 출처
merged_into: marketing-1298
---
location.href나 setTimeout 같은 자바스크립트로 페이지를 이동시키면, 검색로봇은 어느 주소로 이동하는지 알기 어렵습니다. 이렇게 이동 정보를 숨긴 형태는 스팸 문서에서 많이 보이는 방식이라, 좋은 페이지도 중요도가 낮게 평가될 수 있습니다. 주소가 영구히 바뀌었다면 서버에서 301 redirect를 걸어야 기존 검색 정보와 이용자 선호도 정보가 새 주소로 이어집니다. 방문자에게 이동을 안내해야 할 때는 meta refresh도 네이버가 인식하지만, 되도록 HTTP redirect를 쓰는 것이 좋습니다. 홈페이지 제작업체에 이동 방식을 확인하세요.
