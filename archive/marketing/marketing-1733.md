---
id: marketing-1733
domain: marketing
claim: 홈페이지에서 다른 주소로 넘길 때 자바스크립트로 이동시키면 네이버가 스팸 문서를 처리하는 과정에서 좋은 페이지도 저평가할 수 있으므로,
  서버에서 처리하는 HTTP redirect를 써야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-31'
  quote: 양질의 좋은 페이지임에도 스팸 문서 처리 과정에서 불필요하게 중요도가 낮은 것으로 저평가를 받을 수도 있습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-03-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- 홈페이지
- redirect
- 자바스크립트
- 스팸
verified_by: 공식 출처
---
자바스크립트로 이동시키면 네이버 검색로봇이 어느 주소로 넘어가는지 파악하기 어렵습니다. 이동 정보를 숨기는 방식은 스팸 문서에서 많이 발견되어, 양질의 페이지도 중요도가 낮게 평가될 수 있습니다. 메인 페이지가 자바스크립트나 meta refresh로 이동하면 웹마스터도구 소유확인도 되지 않으므로 HTTP redirect를 써야 합니다. 이동이 여러 번 이어지면 수집되지 않을 수 있으니 되도록 한 번에 최종 주소로 보내세요. 중간에 거치는 주소와 최종 주소도 모두 검색로봇이 접근할 수 있어야 합니다.
