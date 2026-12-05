---
id: marketing-1161
domain: marketing
claim: 웹마스터도구에 제출한 사이트맵·RSS 안의 링크가 상대 경로이거나 등록한 사이트와 호스트가 다르면 네이버가 수집하지 않으므로, 링크는
  등록한 주소로 시작하는 전체 주소로 적어야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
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
- 사이트맵
- RSS
- 웹마스터도구
verified_by: 공식 출처
mentions: 1
---
사이트맵(sitemap.xml)과 RSS는 웹마스터도구의 '요청' 메뉴에서 제출합니다. 이 안의 링크가 /post/1 같은 상대 경로이거나, 웹마스터도구에 등록한 주소와 호스트가 다르면(예: www 등록인데 링크는 www 없음) 수집하지 않습니다. 검색에 반영되는 문서 수가 적다면 이 부분부터 확인하세요. RSS에는 최신글을 본문 전체까지 담는 것이 좋고, robots.txt에 Sitemap: 줄로 사이트맵 위치를 적어 둘 수도 있습니다.
