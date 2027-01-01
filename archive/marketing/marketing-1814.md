---
id: marketing-1814
domain: marketing
claim: 홈페이지 방화벽에서 검색로봇을 IP 주소로 차단하면 네이버 로봇의 IP가 언제든 바뀔 수 있어 관리가 어려우므로, 검색로봇의 접근은 robots.txt로
  조절해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2027-01-02'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요. 검색 로봇의 IP 대역은 언제든지 변경될 수 있습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-firewall
  author: 네이버 서치어드바이저
  seen: '2027-01-02'
  quote: 역 DNS 조회를 하여 조회된 도메인이 .naver.com으로 끝나는지 확인합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-03-03'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- 방화벽
- Yeti
- IP차단
verified_by: 공식 출처
---
네이버는 검색로봇을 부득이하게 차단해야 하더라도 IP 기반으로 막지 말라고 안내합니다. 검색로봇의 IP 대역은 언제든지 바뀔 수 있기 때문입니다. 수집되면 안 되는 페이지만 골라 robots.txt에 Disallow로 지정하세요. 접속 기록에 보이는 로봇이 진짜 네이버인지 의심되면 IP를 역 DNS로 조회해 도메인이 .naver.com으로 끝나는지 확인하고, 그 도메인을 다시 조회해 원래 IP와 같은지 보면 됩니다. 보안 업체나 호스팅 업체가 IP 차단을 설정했다면 네이버 로봇이 함께 막히지 않았는지 물어보세요.
