---
id: marketing-1294
domain: marketing
claim: 홈페이지를 잠시 공사하거나 서버에 장애가 생겼을 때는 301이 아니라 302 redirect를 써야 하며, 그래야 네이버가 기존 페이지를
  삭제된 것으로 판단하지 않습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-07'
  quote: 사이트의 장애나 잠시 페이지를 변경할 경우 302 Temporarily Moved 형식의 redirect를 사용해 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- redirect
- '302'
- 리뉴얼
merged_into: marketing-1206
---
사이트를 리뉴얼하는 동안 '공사 중' 페이지로 잠시 보낼 때는 서버에서 302(임시 이동) redirect로 응답해야 합니다. 응답이 없거나 임시 변경을 알리지 않으면 검색로봇이 해당 페이지가 삭제됐거나 다른 내용으로 바뀌었다고 판단해, 이미 수집된 정보가 지워질 수 있습니다. 반대로 주소를 영구히 바꿀 때만 301을 씁니다. 제작업체에 작업 기간 동안 302 방식으로 걸어 달라고 요청하세요.
