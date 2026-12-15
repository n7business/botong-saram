---
id: marketing-1537
domain: marketing
claim: 같은 내용을 여러 주소로 열어 둬야 하는데 301 redirect를 걸기 어렵다면, 각 페이지에 <link rel="canonical">로
  대표 주소를 적어 두어야 검색 결과에 대표 주소로 중복 없이 나올 가능성이 커집니다.
status: merged
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-13'
  quote: 대표 주소로 301 redirect 가 어렵다면 HTML 마크업 시 rel="canonical" 으로 대표 주소를 기입해주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-13'
last_confirmed: '2026-12-13'
review_by: '2027-02-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- canonical
- 중복콘텐츠
verified_by: 공식 출처
merged_into: marketing-1624
---
네이버는 같은 내용의 여러 주소를 대표 주소로 301 redirect하는 것을 먼저 권장합니다. 다만 호스팅이나 플랫폼 제약으로 redirect가 어렵다면 HTML의 <link> 태그로 rel="canonical" 대표 주소를 적을 수 있습니다. 대표 주소는 호스팅 업체가 바뀌어도 그대로인, 손님에게 알리고 싶은 고유 주소로 정하세요. 사이트를 옮긴 뒤에도 새 사이트 모든 페이지에 canonical을 지정해야 검색 노출 주소가 옛 도메인으로 잡히지 않습니다.
