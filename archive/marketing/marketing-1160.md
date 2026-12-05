---
id: marketing-1160
domain: marketing
claim: 페이지에 noindex 메타 태그가 있으면 네이버 검색에서 빠지고, nofollow가 있으면 그 페이지 안의 링크를 수집하지 않습니다.
  그러니 홈페이지 메인이나 글이 검색에 안 나오면 이 태그부터 확인해 지워야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: noindex가 표기된 페이지는 검색 반영에서 제외됩니다.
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
- noindex
- nofollow
- 메타태그
verified_by: 공식 출처
merged_into: marketing-1262
---
홈페이지 제작 업체가 개발 중에 넣어 둔 <meta name="robots" content="noindex">가 그대로 남아 있으면 그 페이지는 검색 결과에 나오지 않습니다. <meta name="robots" content="nofollow">가 있으면 네이버 로봇이 그 페이지에 걸린 링크를 따라가지 않아 안쪽 페이지가 덜 수집됩니다. 메인 페이지나 글이 검색에 나오지 않으면 robots.txt·방화벽 설정과 함께 이 메타 태그를 확인하세요. 중요한 내용을 frame 태그로 감싸거나 자바스크립트로만 불러오는 구조도 피해야 합니다.
