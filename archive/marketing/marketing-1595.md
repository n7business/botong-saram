---
id: marketing-1595
domain: marketing
claim: 홈페이지 주소를 영구히 바꿀 때는 301 redirect를, 서버 장애나 공사로 잠시 다른 페이지를 보여 줄 때는 302 redirect를
  써야 네이버가 기존 검색 정보를 잃지 않습니다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-15'
  quote: 사이트의 장애나 잠시 페이지를 변경할 경우 302 Temporarily Moved 형식의 redirect를 사용해 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- redirect
- '301'
- '302'
- 사이트개편
verified_by: 공식 출처
mentions: 1
---
주소를 바꾸면서 기존 주소를 알려 주지 않으면 네이버 검색로봇은 새 주소를 다른 신규 정보로 판단해, 그동안 쌓인 좋은 검색 정보와 이용자 선호도 정보를 쓰지 못할 수 있습니다. 그래서 영구 이전은 서버에서 301로 응답해야 합니다. 반대로 일시적인 장애나 공사 때 응답이 없거나 다른 내용이 나오면 검색로봇이 페이지가 삭제·변경됐다고 보고 기존 정보를 지울 수 있으므로 302를 써야 합니다. 개편 뒤에도 한동안은 예전에 검색에 나오던 주소들에 redirect를 걸어 두는 것이 좋습니다.
