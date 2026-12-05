---
id: marketing-1264
domain: marketing
claim: 검색로봇을 꼭 막아야 할 때 IP로 차단하면 안 됩니다. 네이버 검색로봇의 IP 대역은 언제든 바뀔 수 있으므로 robots.txt 같은
  표준 방식으로 막아야 합니다.
status: merged
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 부득이하게 검색 로봇을 차단해야 하는 경우 IP 기반으로 차단하지 마세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 방화벽
- Yeti
- 검색로봇
merged_into: marketing-1159
---
보안 업체나 호스팅의 방화벽이 네이버 검색로봇(User-Agent 'Yeti')을 막고 있으면 검색에 나오지 않거나 정보가 갱신되지 않습니다. 검색에 안 나오면 방화벽 설정부터 확인하세요. 어떤 접근이 진짜 네이버 로봇인지 확인하려면 접속 IP를 역 DNS로 조회해 도메인이 .naver.com으로 끝나는지 봅니다. 그다음 그 도메인을 다시 조회해 원래 IP와 같은지 확인합니다. 특정 IP를 고정으로 막거나 허용하는 방식은 IP 대역이 바뀌면 의도와 다르게 동작합니다.
