---
id: marketing-1421
domain: marketing
claim: 홈페이지의 robots.txt 주소가 서버 오류(5xx)를 돌려주면 네이버 검색로봇은 사이트 전체 수집을 막은 것으로 해석하므로, robots.txt는
  일반 텍스트 파일로 만들고 정상 응답(2xx)이 나오게 해야 합니다.
status: merged
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-10'
  quote: "5xx\tServer Error\t'모두 허용하지 않음'으로 해석합니다."
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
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
merged_into: marketing-1562
---
네이버 검색로봇은 robots.txt에 접근했을 때 받은 HTTP 응답 코드에 따라 다르게 움직입니다. 서버 오류(5xx)가 나면 '모두 허용하지 않음'으로 해석해 사이트 전체를 수집하지 않을 수 있습니다. 404 같은 4xx가 나면 '모두 허용'으로 해석합니다. robots.txt를 HTML 문서로 돌려주면 그 안에 규칙이 있어도 robots.txt가 없는 것으로 볼 수 있습니다. 그래서 robots.txt는 사이트 루트에 일반 텍스트 파일(text/plain)로 두고, 웹마스터도구의 robots.txt 도구에서 수집 요청과 검증을 해 두는 것이 좋습니다.
