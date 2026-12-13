---
id: marketing-1564
domain: marketing
claim: 홈페이지 redirect는 연속 5회를 넘기지 말고, 거쳐 가는 주소와 최종 도착 주소가 모두 robots.txt로 막히지 않은 정상
  페이지여야 네이버가 수집합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-14'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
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
- 홈페이지
merged_into: marketing-1460
---
redirect가 여러 번 이어지면 네이버 검색로봇이 정한 횟수를 넘겨 수집하지 않을 수 있으므로 연속 redirect는 최대 5회 안으로 줄이세요. 자기 자신으로 계속 돌아가는 무한 redirect도 수집되지 않습니다. 처음 주소와 최종 주소가 정상이어도 중간 주소 하나가 robots.txt로 막혀 있으면 수집이 안 될 수 있습니다. redirect 문제는 브라우저 화면만으로는 알기 어려우므로 개발자 도구로 확인하거나 제작업체에 점검을 맡기세요.
