---
id: marketing-1387
domain: marketing
claim: 검색 노출을 늘리려고 같은 내용의 사이트나 주소를 여러 개 만들면 중복 판정을 받아 불이익을 받을 수 있습니다. 여러 주소를 꼭 써야
  한다면 대표 주소로 301 redirect하거나 rel="canonical"로 대표 주소를 지정해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 이 경우 검색 노출에 불이익을 받을 수 있으니 유의하세요. 모든 페이지의 제목을 동일하게 표현하지 마세요.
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
- 중복콘텐츠
- canonical
- 도메인
verified_by: 공식 출처
mentions: 2
merged_into: marketing-1261
---
주소(hostname)를 여러 개 쓴다고 네이버 검색에 더 잘 나오지 않습니다. 똑같은 내용은 중복으로 판정되고, 검색로봇의 수집도 방해합니다. www가 붙은 주소와 붙지 않은 주소도 한쪽으로 정해 나머지를 그쪽으로 redirect해야 합니다. 301 redirect가 어렵다면 페이지에 <link rel="canonical">로 대표 주소를 적어 두세요. 그러면 검색 결과에 대표 주소로 중복 없이 나올 가능성이 커집니다. 모든 페이지의 제목을 똑같이 쓰지 말고, 각 페이지 주제를 정확히 설명하는 제목을 붙이는 것도 중요합니다.
