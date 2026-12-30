---
id: marketing-1687
domain: marketing
claim: 네이버에 제출한 사이트맵이나 RSS 안의 링크가 상대 경로이거나 등록한 사이트와 주소(호스트)가 다르면 수집되지 않으므로, 등록한 주소와
  똑같은 전체 URL로 적어야 합니다.
status: merged
evidence: policy
confidence: 0.92
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-30'
  quote: 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- 사이트맵
- RSS
merged_into: marketing-1565
---
사이트맵과 RSS를 제출했는데도 네이버에 반영된 페이지가 적다면 파일 안의 링크부터 확인하세요. '/menu'처럼 앞부분을 생략한 상대 경로는 수집되지 않으므로 'https://www.내도메인.com/menu'처럼 전체 주소로 적어야 합니다. 웹마스터도구에 www가 붙은 주소로 등록했다면 파일 안의 링크도 www가 붙은 주소여야 합니다. 도메인을 바꾸거나 홈페이지를 개편한 뒤에는 옛 주소가 남아 있지 않은지도 다시 확인하세요.
