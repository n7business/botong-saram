---
id: marketing-1458
domain: marketing
claim: 웹마스터도구에 낸 사이트맵·RSS 안의 링크가 상대 경로이거나, 링크의 호스트가 등록한 사이트와 다르면 네이버가 그 링크를 수집하지 않으므로,
  링크는 등록한 사이트와 같은 호스트의 전체 주소로 적어야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-02-09'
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
- 홈페이지
verified_by: 공식 출처
merged_into: marketing-1565
---
네이버 검색에 반영된 홈페이지 문서 수가 적다면 먼저 웹마스터도구에 낸 사이트맵(sitemap.xml)과 RSS를 확인하세요. 링크가 '/menu.html' 같은 상대 경로로 적혀 있으면 수집되지 않습니다. 'https://www.내주소/menu.html'처럼 전체 주소로 적어야 합니다. www가 있는 주소로 사이트를 등록했다면 사이트맵 링크도 www가 있는 주소여야 합니다. 링크의 호스트가 등록한 사이트와 다를 때도 수집하지 않기 때문입니다.
