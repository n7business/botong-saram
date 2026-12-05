---
id: marketing-1259
domain: marketing
claim: 사이트맵이나 RSS 안의 링크를 상대 경로로 쓰거나 등록한 사이트와 다른 호스트로 적으면 네이버가 그 링크를 수집하지 않으므로, 사이트맵·RSS의
  링크는 등록한 주소로 시작하는 전체 주소로 적어야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 링크가 상대 경로로 지정되어 있는 경우, 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 사이트맵
- RSS
- nofollow
merged_into: marketing-1161
---
검색에 잡히는 문서 수가 적다면 먼저 제출한 사이트맵과 RSS의 링크 형식을 확인합니다. '/menu.html'처럼 상대 경로로 적혀 있거나, 등록한 사이트는 www.mysite.com인데 링크는 mysite.com인 경우에는 수집하지 않습니다. 또 페이지에 <meta name="robots" content="nofollow">가 있으면 그 페이지 안의 링크도 따라가지 않으니 해제해야 합니다. 홈페이지 빌더가 만들어 준 사이트맵도 한 번 열어 주소가 맞는지 확인하세요.
