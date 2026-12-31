---
id: marketing-1774
domain: marketing
claim: 홈페이지의 robots.txt 주소가 서버 오류(5xx)를 내면 네이버는 사이트 전체의 수집을 허용하지 않는 것으로 해석하므로, 이 파일이
  정상적으로 열리는지 확인해야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2027-01-01'
  quote: '''모두 허용하지 않음''으로 해석합니다.'
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-03-02'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- robots.txt
- 서버오류
- 웹마스터도구
verified_by: 공식 출처
---
브라우저에서 '내 홈페이지 주소/robots.txt'를 열어 일반 텍스트로 된 규칙이 보이는지 확인하세요. 파일이 아예 없으면(4xx) 네이버는 모두 허용으로 보지만, 서버 오류(5xx)가 나면 모두 허용하지 않음으로 봅니다. 다만 이전에 정상 수집된 규칙이 있으면 일시적으로 그 규칙이 쓰일 수 있습니다. 파일이 HTML 문서로 열리면 적어 둔 차단 규칙이 무시될 수도 있으므로 텍스트 파일로 올려야 합니다. 파일을 고친 뒤에는 웹마스터도구의 robots.txt 도구에서 수집 요청을 눌러 네이버에 빨리 알리세요.
