---
id: marketing-1261
domain: marketing
claim: www가 붙은 주소와 붙지 않은 주소처럼 같은 내용이 여러 주소로 열리면 대표 주소 하나를 정해 나머지를 301 redirect로 보내고,
  그게 어려우면 각 페이지에 rel="canonical"로 대표 주소를 적어야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- canonical
- 301redirect
- www
verified_by: 공식 출처
mentions: 1
---
같은 내용을 여러 호스트·주소로 열어 둬도 검색 노출 가능성은 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다. 특히 www.mysite.com과 mysite.com 가운데 하나를 골라 다른 쪽을 서버에서 301 redirect로 보내야 합니다. 이때 자바스크립트가 아니라 HTTP redirect를 써야 합니다. 호스팅 설정상 redirect가 어렵다면 <link rel="canonical" href="대표주소">를 넣어 대표 주소를 알려 줍니다. 그러면 검색 결과에 중복 없이 대표 주소로 나올 가능성이 커집니다.
