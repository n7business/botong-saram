---
id: marketing-1157
domain: marketing
claim: 홈페이지 서버에 오류가 나서 robots.txt 요청에 5xx 응답이 나가면 네이버 검색로봇은 사이트 전체를 '수집 금지'로 해석하므로,
  robots.txt는 루트에 일반 텍스트 파일로 두고 정상(2xx) 응답이 나가는지 확인해야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: '''모두 허용하지 않음''으로 해석합니다.'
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
- robots.txt
- 응답코드
- 웹마스터도구
verified_by: 공식 출처
merged_into: marketing-1263
---
네이버 검색로봇은 robots.txt를 요청했을 때 받은 응답 코드에 따라 다르게 움직입니다. 5xx 서버 오류가 나면 '모두 허용하지 않음'으로 해석하므로 검색 수집이 막힐 수 있습니다. 4xx 오류가 나거나 redirect가 5번을 넘으면 '모두 허용'으로 처리합니다. robots.txt가 HTML 문서로 나가면 안에 규칙이 적혀 있어도 파일이 없는 것으로 해석될 수 있습니다. 그러니 robots.txt는 사이트 루트에 text/plain 파일로 두고, 웹마스터도구의 robots.txt 도구로 수집 요청과 검증을 해 두는 것이 좋습니다.
