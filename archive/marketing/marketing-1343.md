---
id: marketing-1343
domain: marketing
claim: 홈페이지 페이지의 meta 태그에 nofollow가 들어 있으면 네이버 검색로봇이 그 페이지 안의 링크를 따라가지 않으므로, 검색에 나오는
  문서 수가 적다면 nofollow를 풀어야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-08'
  quote: nofollow가 표기된 페이지의 경우 페이지 내 링크 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-02-06'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- nofollow
- meta태그
verified_by: 공식 출처
---
홈페이지 제작 도구나 테마 설정 때문에 페이지에 <meta name="robots" content="nofollow">가 들어가 있는 경우가 있습니다. 이렇게 되면 네이버 검색로봇이 그 페이지에 걸린 링크를 수집하지 않아 안쪽 페이지가 검색에 잘 반영되지 않습니다. 메뉴 페이지나 목록 페이지처럼 다른 글로 연결되는 페이지라면 nofollow를 빼야 합니다. noindex가 함께 들어 있으면 그 페이지는 아예 검색에서 빠지니 같이 확인해야 합니다.
