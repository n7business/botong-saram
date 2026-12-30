---
id: marketing-1565
domain: marketing
claim: 홈페이지 페이지에 meta nofollow를 넣거나 사이트맵·RSS 링크를 상대 경로나 등록한 사이트와 다른 호스트로 적으면 네이버가
  그 링크를 수집하지 않으므로, 검색에 잡히는 문서 수가 적다면 이 세 가지부터 확인하고 사이트맵·RSS 링크는 등록한 주소와 같은 호스트의 전체
  URL로 적어야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-14'
  quote: nofollow가 표기된 페이지의 경우 페이지 내 링크 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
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
- nofollow
verified_by: 공식 출처
mentions: 1
---
<meta name="robots" content="nofollow">가 붙은 페이지는 그 안의 링크를 네이버가 따라가지 않습니다. 웹마스터도구에 낸 사이트맵과 RSS 안의 링크가 상대 경로이거나, 등록한 사이트와 호스트가 다르면(예: www 유무 불일치) 수집하지 않습니다. 사이트맵과 RSS의 링크는 등록한 호스트 그대로 절대 경로로 적으세요. 네이버 검색에 반영된 문서 수가 기대보다 적다면 nofollow 표기, 상대 경로, 호스트 불일치를 차례로 확인하세요.
