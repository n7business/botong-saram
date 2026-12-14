---
id: marketing-1503
domain: marketing
claim: 홈페이지 도메인을 옮길 때 이전이 끝나기 전에 옛 사이트에 robots.txt 차단을 걸거나 서버를 먼저 꺼 버리면 네이버가 이전 사실을
  확인하지 못하므로, 옛 주소마다 새 주소로 1:1 301 redirect를 걸어 두고 주요 페이지가 넘어간 것을 확인한 뒤에 닫아야 합니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: 이전이 완료될 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버의 네트워크를 먼저 정지하거나 블럭하지 마세요
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 도메인이전
- '301'
- 사이트이전
verified_by: 공식 출처
mentions: 1
---
도메인을 옮길 때는 새 사이트로 콘텐츠와 이미지·파일을 옮기고 새 사이트의 robots.txt는 모두 허용으로 둡니다. 옛 주소 각각을 같은 내용의 새 주소로 1:1 301 redirect하고, 새 사이트의 모든 페이지에 canonical 주소를 지정합니다. 그다음 새 사이트를 웹마스터도구에 등록하고 사이트맵을 제출하세요. 새 도메인을 검색로봇이 알아보기까지 최소 2~3일이 걸릴 수 있습니다. 옛 사이트를 먼저 막거나 끄면 로봇이 옮겨 간 사실을 확인하지 못하므로, 주요 페이지가 모두 바뀐 것을 확인한 뒤에 서버를 종료하세요.
