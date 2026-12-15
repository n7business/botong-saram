---
id: marketing-1624
domain: marketing
claim: www가 붙은 주소와 안 붙은 주소처럼 같은 내용이 여러 주소로 열린다면 대표 주소 하나로 301 redirect하고, 그게 어려우면
  페이지에 rel="canonical"로 대표 주소를 적어야 검색 결과가 중복 없이 대표 주소로 나옵니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-16'
  quote: 여러 주소를 꼭 써야 한다면 대표(canonical) 주소로 301 redirect 해 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 검색 노출량을 늘이기 위하여 동일한 콘텐츠로 구성된 여러 개의 사이트를 개설하는 경우가 있습니다. 이 경우 검색 노출에 불이익을 받을
    수 있으니 유의하세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- canonical
- redirect
- 홈페이지
verified_by: 공식 출처
mentions: 2
---
주소를 여러 개 쓴다고 검색 노출이 늘지는 않고, 같은 내용은 중복 판정을 받습니다. www가 있는 주소와 없는 주소 중 하나를 대표로 정하고 나머지는 서버에서 301 redirect로 보내세요. 자바스크립트(document.location)로 넘기는 방식은 쓰지 마세요. 서버 설정을 바꿀 수 없다면 각 페이지의 <link rel="canonical">에 대표 주소를 적습니다.
