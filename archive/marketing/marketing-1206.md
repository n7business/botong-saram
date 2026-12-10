---
id: marketing-1206
domain: marketing
claim: 홈페이지 점검이나 일시 장애로 잠깐 다른 페이지(공사중 안내 등)를 보여 줄 때는 302 redirect를 써야 합니다. 그렇지 않으면
  네이버 검색로봇이 원래 페이지가 삭제됐다고 보고 기존 검색 정보를 지울 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: 사이트의 장애나 잠시 페이지를 변경할 경우 302 Temporarily Moved 형식의 redirect를 사용해 주세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-02-03'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- redirect
- '302'
- 점검
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1385
---
사이트가 일시적으로 응답하지 않거나 잠시 다른 내용을 보여 주면, 검색로봇이 페이지가 삭제되었거나 다른 정보로 바뀌었다고 잘못 판단할 수 있습니다. 그러면 이미 수집된 원래 페이지의 검색 정보가 지워질 수 있습니다. 리뉴얼 공사나 서버 점검 중에 공사중 페이지로 보낼 때는 영구 이동인 301 대신 일시 이동인 302 redirect를 서버에 설정하세요. 점검이 끝나면 redirect를 풀어 원래 페이지로 되돌리면 됩니다.
