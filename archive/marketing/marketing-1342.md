---
id: marketing-1342
domain: marketing
claim: 네이버에 제출한 사이트맵이나 RSS 안의 링크가 상대 경로로 적혀 있거나 등록한 사이트와 호스트가 다르면 네이버가 그 링크를 수집하지
  않습니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-08'
  quote: 링크가 상대 경로로 지정되어 있는 경우, 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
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
- 수집
merged_into: marketing-1161
---
네이버 검색에 나오는 내 홈페이지 문서 수가 적다면 먼저 제출한 사이트맵과 RSS를 점검해야 합니다. 그 안의 링크가 '/post/1'처럼 상대 경로로 적혀 있으면 수집되지 않습니다. 링크의 호스트가 웹마스터도구에 등록한 사이트와 다를 때도 마찬가지입니다. 예를 들어 www 주소로 등록했는데 사이트맵에는 www가 없는 주소로 적힌 경우입니다. 링크는 'https://등록한주소/...' 형태의 전체 주소로 적어야 합니다.
