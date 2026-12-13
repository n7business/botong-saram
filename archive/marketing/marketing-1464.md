---
id: marketing-1464
domain: marketing
claim: 홈페이지가 네이버 검색에 안 나오거나 정보가 바뀌지 않는다면 서버 방화벽이 네이버 검색로봇(User-Agent 'Yeti')을 막고 있지
  않은지 확인해야 하며, 네이버 로봇이 맞는지는 IP를 역 DNS로 조회해 .naver.com으로 끝나는지로 가릴 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-firewall
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: 방화벽의 제한 설정 때문에 접근이 차단되지는 않았는지 점검해야합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-02-09'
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
- 홈페이지
verified_by: 공식 출처
merged_into: marketing-1563
---
악성 접근을 막으려고 설정한 방화벽이나 보안 플러그인이 네이버 검색로봇까지 막는 경우가 있습니다. 네이버 검색로봇의 이름(User-Agent)은 Yeti이니 방화벽 허용 목록에 넣어 두세요. 접근 기록의 IP가 진짜 네이버 로봇인지 의심되면 그 IP를 역 DNS로 조회해 .naver.com으로 끝나는지 봅니다. 그 도메인을 다시 조회해 원래 IP와 같은지도 확인하세요. 로봇의 IP는 예고 없이 바뀌므로 IP를 고정으로 허용하거나 차단하는 방식은 피해야 합니다.
