---
id: marketing-1385
domain: marketing
claim: 홈페이지 주소를 영구히 바꿀 때는 301 redirect를, 서버 장애나 공사로 잠시 다른 페이지를 보여 줄 때는 302 redirect를
  써야 네이버가 기존 검색 정보를 잃지 않습니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 사이트나 페이지를 변경할 경우 301 Permanently Moved 형식의 redirect를 사용해 주세요.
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
- redirect
- '301'
- '302'
- 홈페이지개편
verified_by: 공식 출처
mentions: 1
---
주소를 바꾸면서 301 redirect를 쓰지 않으면 네이버 검색로봇이 새 주소를 전혀 다른 신규 문서로 판단할 수 있습니다. 그러면 기존 주소가 쌓아 온 좋은 검색 정보와 이용자 선호도 정보를 이어받지 못할 수 있습니다. 반대로 잠시 공사 중 페이지로 돌릴 때 응답이 없거나 영구 이동으로 처리하면, 검색로봇이 원래 페이지가 삭제됐거나 바뀐 것으로 보고 기존 정보를 지울 수 있습니다. 그래서 일시적인 변경에는 302를 써야 합니다. 두 경우 모두 서버에서 HTTP 방식으로 응답해야 합니다.
