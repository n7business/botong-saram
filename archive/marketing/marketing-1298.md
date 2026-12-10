---
id: marketing-1298
domain: marketing
claim: 홈페이지의 메뉴·버튼 링크를 자바스크립트(onClick)로만 만들거나 페이지를 자바스크립트로 redirect하면 네이버 검색로봇이 연결된
  주소를 파악하기 어렵고 스팸처럼 낮게 평가받을 수 있으므로, 링크는 표준 <a href> 태그로, 주소 이동은 서버의 HTTP redirect(영구
  이동은 301)로 처리해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-07'
  quote: 양질의 좋은 페이지임에도 스팸 문서 처리 과정에서 불필요하게 중요도가 낮은 것으로 저평가를 받을 수도 있습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-07'
  quote: 대상 링크가 자바스크립트 함수로만 표현되어 있어서 검색로봇은 해당 링크의 정확한 URL을 파악할 수 없음
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: '2027-01-27'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 자바스크립트
- 링크
- redirect
- nofollow
verified_by: 공식 출처
mentions: 2
---
<span onClick="goto()">처럼 자바스크립트 함수로만 만든 링크는 검색로봇이 실제 URL을 알 수 없어, 그 너머에 있는 페이지까지 수집하지 못합니다. 링크는 <a href="전체 주소"> 형태로 걸어야 합니다. location.href 같은 자바스크립트 redirect도 검색로봇이 이해하기 어렵습니다. 게다가 redirect를 숨기는 방식은 스팸 문서에서 자주 쓰여, 좋은 페이지라도 중요도가 낮게 평가될 수 있습니다. 검색에 잡히는 문서 수가 적다면 페이지 meta 태그에 nofollow가 들어 있지 않은지도 함께 확인하세요.
