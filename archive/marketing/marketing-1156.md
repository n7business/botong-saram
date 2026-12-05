---
id: marketing-1156
domain: marketing
claim: 같은 내용의 홈페이지를 여러 주소(www 있는 주소와 없는 주소, 옛 도메인 등)로 열어 두어도 네이버 검색 노출은 늘지 않고 중복으로
  판정되므로, 대표 주소 하나를 정해 나머지 주소는 301 redirect로 대표 주소에 연결해야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-11-30'
last_confirmed: '2026-11-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- 홈페이지
- canonical
- 301redirect
- 중복콘텐츠
verified_by: 공식 출처
merged_into: marketing-1261
---
검색에 더 많이 나오려고 같은 내용의 사이트를 여러 주소로 만들어도 노출 가능성은 높아지지 않고, 오히려 중복 콘텐츠로 판정받습니다. 주소가 여러 개 필요하다면 손님에게 알릴 대표(canonical) 주소 하나를 정하고, 다른 주소로 들어오면 대표 주소로 가도록 301 redirect를 걸어야 합니다. www가 붙은 주소와 붙지 않은 주소도 한쪽으로 모아야 합니다. 이때 자바스크립트 이동이 아니라 서버의 HTTP redirect를 써야 합니다. 301 설정이 어려우면 페이지 HTML에 rel="canonical"로 대표 주소를 적어 두면 됩니다.
