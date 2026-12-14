---
id: marketing-1501
domain: marketing
claim: 서버 장애나 공사 때문에 잠시 다른 페이지로 돌릴 때는 302 redirect를 써야 합니다. 그렇지 않으면 네이버 검색로봇이 원래 페이지가
  지워졌다고 판단해 기존 검색 정보를 없앨 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: 사이트에 일시적인 장애가 있거나 잠시 페이지를 변경 시 http 규약에 따라 302형식의 redirect를 사용하여 서버에서 응답해주시기
    바랍니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-02-10'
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
- '301'
- 서버장애
verified_by: 공식 출처
merged_into: marketing-1595
---
사이트에 일시적인 장애가 있거나 잠시 '공사 중' 페이지로 돌려야 할 때가 있습니다. 이때 검색로봇이 응답을 받지 못하거나 바뀐 내용을 보면 페이지가 삭제됐거나 다른 정보로 바뀐 것으로 잘못 판단할 수 있습니다. 기존 검색 노출을 지키려면 서버에서 302(임시 이동) 형식으로 redirect를 거세요. 반대로 주소를 아예 바꿀 때는 301(영구 이동)을 써야 기존 평가와 이용자 선호도 정보가 새 주소로 이어집니다.
