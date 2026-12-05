---
id: marketing-1163
domain: marketing
claim: 홈페이지 도메인을 옮길 때는 옛 주소의 페이지마다 새 주소의 같은 페이지로 1:1 301 redirect를 걸고 한동안 유지해야 합니다.
  대표 주소를 자주 바꾸면 사이트 품질 평가에 영향이 있으니, 이전은 브랜드 변경처럼 꼭 필요할 때만 해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: 콘텐츠의 redirect는 URL 기준으로 1:1로 대응되어야 합니다.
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
- 사이트이전
- 도메인변경
- 301redirect
verified_by: 공식 출처
merged_into: marketing-1265
---
도메인을 바꾸면 옛 사이트가 받던 품질 평가가 새 사이트로 넘어가는 데 시간이 걸리고, 그동안 검색 결과가 달라질 수 있습니다. 옛 주소로 들어오면 새 주소의 같은 페이지로 가도록 URL마다 1:1로 HTTP 301 redirect를 걸고, 새 사이트 모든 페이지에 canonical 주소를 지정하세요. 그다음 새 사이트를 웹마스터도구에 등록하고 사이트맵을 제출합니다. 작은 사이트는 모든 URL을 한 번에 옮기는 편이 낫습니다. redirect 변경은 반영에 시간이 걸리니 옛 URL의 redirect는 한동안 유지하는 것이 좋습니다.
