---
id: marketing-1562
domain: marketing
claim: 홈페이지 robots.txt는 일반 텍스트(text/plain)로 정상 응답(2xx)을 돌려줘야 하며, 서버 오류(5xx)가 나면 네이버
  검색로봇은 사이트 전체를 '수집 금지'로, HTML 문서로 응답되면 robots.txt가 없는 것(모두 허용)으로 해석할 수 있습니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-14'
  quote: 5xx Server Error '모두 허용하지 않음'으로 해석합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
review_by: '2027-02-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- robots.txt
- 홈페이지
verified_by: 공식 출처
mentions: 1
---
robots.txt는 사이트 루트(예: www.내도메인.com/robots.txt)에 일반 텍스트 파일로 두어야 합니다. HTML 문서로 돌려주면 안에 규칙을 제대로 적었어도 네이버가 'robots.txt 없음(모두 허용)'으로 해석할 수 있습니다. robots.txt 주소가 5xx 서버 오류를 내면 네이버는 '모두 허용하지 않음'으로 해석합니다. 이전에 정상 수집된 규칙이 있으면 잠시 그 규칙을 쓰기는 합니다. 4xx 오류는 '모두 허용'으로, redirect가 5번을 넘으면 중단하고 '모두 허용'으로 해석합니다. 고친 뒤에는 웹마스터도구 robots.txt 도구에서 수집 요청과 검증을 해 두세요.
