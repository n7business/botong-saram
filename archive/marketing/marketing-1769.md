---
id: marketing-1769
domain: marketing
claim: 홈페이지가 네이버 검색에 나오지 않거나 바뀐 정보가 반영되지 않는다면, robots.txt와 방화벽이 네이버 검색로봇 'Yeti'를 막고
  있지 않은지 확인해야 합니다.
status: verified
evidence: policy
confidence: 0.93
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-firewall
  author: 네이버 서치어드바이저
  seen: '2027-01-01'
  quote: 방화벽의 제한 설정 때문에 접근이 차단되지는 않았는지 점검해야합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2027-01-01'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요.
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
- 검색로봇
- 방화벽
- robots.txt
verified_by: 공식 출처
---
악성 접속을 막으려고 켜 둔 방화벽이 네이버 검색로봇까지 차단하는 경우가 있습니다. 호스팅 업체나 제작업체에 이름(User-Agent)이 Yeti인 로봇의 접근이 허용되어 있는지 확인해 달라고 요청하세요. robots.txt에도 Yeti를 막는 Disallow 규칙이 있는지 함께 봐야 합니다. 검색로봇의 IP 대역은 언제든 바뀔 수 있으므로 IP 기준으로 차단하지 말고, 접근 제어는 robots.txt로 하는 것이 네이버의 권장 방식입니다. 접속한 로봇이 진짜 네이버 로봇인지 의심되면 역 DNS 조회 결과가 .naver.com으로 끝나는지 확인하고, 그 도메인을 다시 조회해 원래 IP와 같은지 대조하세요.
