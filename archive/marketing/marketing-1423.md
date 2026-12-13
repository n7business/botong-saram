---
id: marketing-1423
domain: marketing
claim: 네이버 검색로봇을 막아야 할 때 IP 주소로 차단하지 말아야 합니다. 검색로봇의 IP 대역은 언제든 바뀔 수 있으므로 robots.txt로
  접근을 조절해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-10'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요.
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
- 방화벽
- 검색로봇
verified_by: 공식 출처
merged_into: marketing-1563
---
부득이하게 검색로봇을 막아야 할 때 방화벽에서 IP로 차단하면, 나중에 로봇의 IP 대역이 바뀌었을 때 엉뚱하게 막히거나 풀릴 수 있습니다. 네이버는 표준 방식인 robots.txt로 접근을 제어하라고 권장합니다. 검색에 나오지 않거나 정보가 갱신되지 않는다면 방화벽이 User-Agent 이름 'Yeti'나 IP 때문에 네이버 로봇을 막고 있지 않은지 점검해야 합니다. 접근한 IP가 진짜 네이버 로봇인지는 역 DNS 조회 결과가 .naver.com으로 끝나는지 보고 확인할 수 있습니다.
