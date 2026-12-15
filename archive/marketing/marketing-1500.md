---
id: marketing-1500
domain: marketing
claim: 같은 내용을 www가 있는 주소와 없는 주소처럼 여러 주소로 열어 두면 검색 노출이 늘지 않고 중복 판정만 받으므로, 대표 주소 하나를
  정해 나머지 주소는 301 redirect로 보내야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-create
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 검색 노출량을 늘이기 위하여 동일한 콘텐츠로 구성된 여러 개의 사이트를 개설하는 경우가 있습니다. 이 경우 검색 노출에 불이익을 받을
    수 있으니 유의하세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-12'
last_confirmed: '2026-12-15'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 대표주소
- canonical
- '301'
- 중복콘텐츠
verified_by: 공식 출처
mentions: 2
merged_into: marketing-1624
---
주소를 여러 개 쓴다고 네이버 검색에 나올 가능성이 높아지지는 않습니다. 똑같은 내용은 중복 판정을 받고 검색로봇의 수집도 방해합니다. 옛 주소 유지 같은 사정으로 여러 주소를 꼭 써야 한다면 대표(canonical) 주소로 301 redirect를 거세요. www가 있는 주소와 없는 주소도 한쪽으로 모아야 합니다. redirect는 자바스크립트가 아닌 HTTP redirect로 걸어야 하고, 이 방법이 어렵다면 페이지에 rel="canonical"로 대표 주소를 적어 두면 됩니다.
