---
id: marketing-1159
domain: marketing
claim: 네이버 검색로봇을 막아야 할 때 방화벽에서 IP로 차단하지 마세요. 로봇의 IP 대역은 언제든 바뀔 수 있으니 robots.txt로 막아야
  합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요.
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
- 방화벽
- Yeti
- 검색로봇
verified_by: 공식 출처
mentions: 1
---
부득이하게 검색로봇을 차단해야 한다면 IP 기반으로 막지 말고 표준 방식인 robots.txt를 써야 합니다. 네이버 검색로봇의 IP 대역은 예고 없이 바뀔 수 있어서, IP로 막으면 의도와 다르게 차단되거나 빠져나갈 수 있습니다. 홈페이지가 검색에 나오지 않거나 정보가 갱신되지 않으면 웹 서버나 방화벽이 Yeti(네이버 검색로봇 이름)를 막고 있지 않은지 먼저 확인해야 합니다. 접속 기록이 진짜 네이버 로봇인지는 역 DNS 조회 결과가 .naver.com으로 끝나는지로 확인할 수 있습니다.
