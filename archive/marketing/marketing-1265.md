---
id: marketing-1265
domain: marketing
claim: 홈페이지 주소를 바꿀 때는 옛 주소마다 새 주소로 1:1 대응되는 301 redirect를 걸고, redirect는 5번 넘게 이어지지
  않게 해야 합니다. 대표 주소를 자주 바꾸면 사이트 품질 평가에 영향이 가므로 상호 변경처럼 꼭 필요할 때만 옮겨야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 사이트의 대표 주소를 자주 변경하는 것은 사이트 품질 평가 지수에 영향을 발생시키므로
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 사이트이전
- 301redirect
- 리다이렉트체인
verified_by: 공식 출처
mentions: 2
merged_into: marketing-1389
---
도메인을 바꾸면 옛 사이트가 받던 품질 평가가 새 주소로 옮겨 가기까지 시간이 걸리고, 그동안 검색 결과가 흔들릴 수 있습니다. 옮길 때는 옛 페이지 하나하나를 같은 내용의 새 페이지로 연결해야 합니다. 모두 첫 화면으로 보내면 안 됩니다. 새 사이트 모든 페이지에 canonical을 지정한 뒤, 웹마스터도구에 새 사이트를 등록하고 사이트맵을 냅니다. 새 도메인을 검색로봇이 인식하는 데 최소 2~3일이 걸릴 수 있습니다. 연속 redirect는 5회를 넘기지 말고, 거쳐 가는 주소와 최종 주소가 모두 robots.txt로 막혀 있지 않아야 수집됩니다. 검색 반영에 시간이 걸리므로 옛 주소의 redirect는 한동안 유지하세요.
