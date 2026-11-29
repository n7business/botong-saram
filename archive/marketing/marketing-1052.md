---
id: marketing-1052
domain: marketing
claim: 홈페이지 도메인은 브랜드 변경처럼 꼭 필요할 때만 옮기고, 옮길 때는 구 주소의 각 페이지를 새 주소의 같은 페이지로 1:1 301 redirect하고
  새 사이트 모든 페이지에 canonical을 지정하되, 이전이 끝날 때까지 구 사이트에 robots.txt 차단을 걸거나 서버를 먼저 끄지 말고
  주요 페이지가 모두 바뀐 것을 확인한 뒤 정리해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-25'
  quote: 사이트의 대표 주소를 자주 변경하는 것은 사이트 품질 평가 지수에 영향을 발생시키므로
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-11-25'
last_confirmed: '2026-11-25'
review_by: '2027-01-22'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- 사이트이전
- 도메인변경
- canonical
verified_by: 공식 출처
mentions: 1
---
도메인을 바꾸면 옛 사이트가 받던 품질 평가가 새 사이트로 넘어가기까지 시간이 걸리고, 그동안 검색 결과가 달라질 수 있습니다. 소규모 사이트는 모든 주소를 한 번에 옮기는 것이 좋습니다. 이미지와 파일까지 새 사이트로 옮기세요. 새 도메인을 검색로봇이 인식하는 데는 최소 2~3일이 걸릴 수 있습니다. 새 사이트는 robots.txt로 모두 허용하고, 옛 주소마다 새 주소로 301 redirect를 겁니다. 새 사이트의 모든 페이지에 canonical을 지정한 뒤 웹마스터도구에 새 사이트를 등록하고 사이트맵을 제출하세요.
