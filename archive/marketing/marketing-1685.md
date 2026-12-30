---
id: marketing-1685
domain: marketing
claim: 홈페이지가 네이버 검색에 안 나오거나 바뀐 내용이 반영되지 않으면 방화벽이 네이버 검색로봇(Yeti)을 막고 있지 않은지 확인하고, 로봇을
  제어할 때는 IP 차단 대신 robots.txt를 써야 합니다.
status: merged
evidence: policy
confidence: 0.92
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-firewall
  author: 네이버 서치어드바이저
  seen: '2026-12-30'
  quote: 방화벽의 제한 설정 때문에 접근이 차단되지는 않았는지 점검해야합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-30'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요.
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
- 방화벽
- Yeti
- robots.txt
merged_into: marketing-1563
---
네이버 검색로봇의 이름은 Yeti입니다. 악성 접속을 막으려고 켜 둔 방화벽이 이 로봇까지 차단하면 홈페이지가 검색에 나오지 않거나 정보가 갱신되지 않을 수 있습니다. 호스팅 업체나 제작업체에 'Yeti 접근이 허용되어 있는지' 확인을 요청하세요. 검색로봇의 IP 대역은 언제든 바뀔 수 있으므로 IP 기준으로 차단하지 말고 robots.txt로 제어하는 것이 좋습니다. 접속한 로봇이 진짜 네이버 로봇인지 의심되면 그 IP를 역 DNS 조회해 도메인이 .naver.com으로 끝나는지 보고, 그 도메인을 다시 조회해 원래 IP와 같은지 확인하면 됩니다.
