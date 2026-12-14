---
id: marketing-1597
domain: marketing
claim: 홈페이지를 새 도메인으로 옮길 때는 이전이 끝나기 전에 구 사이트에 robots.txt 차단을 걸거나 서버를 먼저 끄지 말고, 구 주소마다
  새 주소로 1:1 301 redirect를 걸어 둔 상태를 유지해야 합니다.
status: merged
evidence: policy
confidence: 0.88
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 이전이 완료될 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버의 네트워크를 먼저 정지하거나 블럭하지 마세요
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- 사이트이전
- 도메인변경
- '301'
merged_into: marketing-1503
---
검색로봇은 구 사이트에 직접 들어가 봐야 문서가 옮겨졌다는 것을 알 수 있는데, robots.txt나 서버 차단을 먼저 하면 그 확인조차 막혀 이전이 제대로 반영되지 않을 수 있습니다. 네이버가 안내하는 순서는 콘텐츠 이동 → 새 도메인 연결 → 새 사이트 robots.txt 전체 허용과 구 주소의 301 redirect(URL 단위 1:1) → 새 사이트 모든 페이지에 canonical 지정 → 웹마스터도구 등록과 사이트맵 제출입니다. 중소규모 사이트는 모든 URL을 한 번에 옮기는 것이 권장되며, 도메인 인식에는 최소 2~3일이 걸릴 수 있습니다. 구 사이트는 주요 페이지가 모두 바뀐 것을 확인하고 유입이 없어진 뒤에 닫으세요.
