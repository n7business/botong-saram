---
id: marketing-1389
domain: marketing
claim: 홈페이지 도메인을 옮길 때는 옛 주소마다 새 주소로 1:1 301 redirect를 5번 넘게 이어지지 않게 걸고, 새 주소의 주요 페이지가
  검색에 반영된 것을 확인하기 전까지 옛 사이트를 robots.txt로 막거나 서버를 끄지 말아야 하며, 대표 주소를 자주 바꾸면 사이트 품질 평가에
  영향이 가므로 상호 변경처럼 꼭 필요할 때만 옮겨야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 이전이 완료될 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버의 네트워크를 먼저 정지하거나 블럭하지 마세요
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-02-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 사이트이전
- 도메인변경
- '301'
verified_by: 공식 출처
mentions: 2
---
중소규모 사이트는 모든 주소를 한 번에 옮기는 것이 권장됩니다. 옛 주소로 들어오면 대응하는 새 주소로 HTTP 301 redirect가 되게 하고, 새 사이트의 모든 페이지에는 canonical 주소를 지정합니다. 그다음 새 사이트를 웹마스터도구에 등록하고 사이트맵을 제출합니다. 옛 사이트에 robots.txt를 먼저 걸거나 서버·네트워크를 먼저 끊으면, 검색로봇이 문서가 옮겨졌는지 확인하러 들어오는 것까지 막힙니다. 주요 페이지가 모두 새 주소로 바뀐 것을 확인한 뒤에 옛 사이트를 닫으세요. 대표 주소를 자주 바꾸면 사이트 품질 평가에 영향을 주므로, 이전은 브랜드 변경처럼 꼭 필요할 때만 하는 것이 좋습니다.
