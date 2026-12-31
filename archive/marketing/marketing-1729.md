---
id: marketing-1729
domain: marketing
claim: 홈페이지가 www를 붙인 주소와 뺀 주소로 모두 열린다면 한쪽을 대표 주소로 정해 301 redirect를 걸어야 네이버 검색에서 중복
  없이 대표 주소로 노출될 가능성이 커집니다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-31'
  quote: 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다.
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
- 대표주소
- 301redirect
- canonical
verified_by: 공식 출처
---
네이버는 여러 주소를 쓴다고 검색에 노출될 가능성이 높아지지 않으며, 똑같은 내용은 중복 판정을 받는다고 안내합니다. 먼저 www를 붙인 주소와 뺀 주소로 각각 접속해 한 주소로 모이는지 확인하세요. 따로 열린다면 원하는 쪽을 대표 주소로 정하고, 다른 쪽은 301 redirect로 넘깁니다. 이때 자바스크립트 이동이 아니라 HTTP redirect를 써야 합니다. 301 redirect를 걸기 어렵다면 HTML에 rel="canonical"로 대표 주소를 적어 두세요.
