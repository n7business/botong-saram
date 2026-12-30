---
id: marketing-1688
domain: marketing
claim: 홈페이지 도메인을 옮길 때는 옛 사이트를 먼저 끄거나 robots.txt로 막지 말고, 옛 페이지마다 대응하는 새 페이지로 301 redirect를
  걸어 둔 채 네이버 검색 결과가 새 주소로 바뀔 때까지 유지해야 합니다.
status: merged
evidence: policy
confidence: 0.94
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: 네이버 서치어드바이저
  seen: '2026-12-30'
  quote: 콘텐츠의 redirect는 URL 기준으로 1:1로 대응되어야 합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- 도메인이전
- 301redirect
merged_into: marketing-1503
---
옛 사이트를 먼저 막거나 서버를 끄면 네이버 검색로봇이 이전 사실을 확인할 수 없어 새 주소가 제대로 반영되지 않을 수 있습니다. 옛 페이지와 새 페이지를 1:1로 짝지어 301 redirect를 걸고, 새 사이트의 모든 페이지에는 canonical로 새 주소를 지정하세요. 이어서 웹마스터도구에 새 사이트를 등록하고 사이트맵을 제출합니다. 옛 주소가 검색에 계속 나오면 웹마스터도구의 '웹 페이지 수집 요청'을 쓰면 됩니다. 옛 사이트로 들어오는 방문자가 없어진 것을 확인한 뒤에 서버를 종료하세요. 품질 평가가 새 주소로 옮겨 가는 데 시간이 걸리므로 일정 기간 검색 결과가 달라질 수 있다는 점도 감안해야 합니다.
