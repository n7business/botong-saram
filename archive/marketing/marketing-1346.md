---
id: marketing-1346
domain: marketing
claim: 홈페이지 개편으로 redirect를 여러 번 거치게 했다면 중간에 거치는 주소까지 모두 수집이 가능해야 하고, 검색 반영에는 시간이 걸리므로
  한동안은 기존에 검색에 나오던 옛 주소에도 redirect를 유지해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-08'
  quote: 특히 여러번 연결된 리다이렉션의 경우, 연결 과정에 있는 모든 주소들은 수집이 가능해야 합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-02-06'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- redirect
- 사이트개편
verified_by: 공식 출처
merged_into: marketing-1162
---
옛 주소에서 새 주소로 넘어가는 과정에 robots.txt로 막힌 주소가 하나라도 끼어 있으면, 처음과 마지막 주소가 정상이어도 수집이 안 될 수 있습니다. 마지막에 도착하는 주소가 없는 페이지이거나 로봇이 접근할 수 없는 페이지여도 안 됩니다. 네이버는 문서를 수집한 뒤 별도 과정에서 redirect와 사이트 구조를 종합해 갱신하므로 반영에 시간이 걸립니다. 그동안 손님이 옛 주소로 들어와도 새 페이지로 연결되도록 옛 주소의 redirect를 한동안 남겨 두어야 합니다. redirect가 제대로 이어지는지는 눈으로 확인하기 어려우니 브라우저 개발자 도구로 보거나 제작업체에 점검을 맡기는 것이 좋습니다.
