---
id: marketing-1620
domain: marketing
claim: 홈페이지나 메인 페이지에 <meta name="robots" content="noindex">가 들어 있으면 그 페이지는 네이버 검색
  반영에서 빠지므로, 메인 페이지가 검색에 안 나오면 이 태그부터 지워야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-16'
  quote: noindex가 표기된 페이지는 검색 반영에서 제외됩니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-02-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 홈페이지
- noindex
verified_by: 공식 출처
---
홈페이지 제작업체가 개발 중에 넣어 둔 noindex 태그가 그대로 남아 있으면 그 페이지는 네이버 검색 결과에 나오지 않습니다. 메인 페이지나 특정 글이 검색되지 않으면 페이지 소스에서 meta robots 태그에 noindex가 있는지 먼저 확인하세요. 있다면 제작업체나 기술담당자에게 삭제를 요청합니다. 같은 자리에 nofollow가 있으면 그 페이지의 링크도 수집되지 않으니 함께 확인하세요.
