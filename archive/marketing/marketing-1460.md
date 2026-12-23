---
id: marketing-1460
domain: marketing
claim: redirect가 연달아 이어지면 5회를 넘기지 말아야 하고, 중간에 거치는 주소 하나라도 robots.txt 등으로 막혀 있으면 처음과
  마지막 주소가 정상이어도 네이버가 수집하지 못할 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-02-09'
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
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1162
---
홈페이지를 개편하며 주소를 여러 번 바꾸면 옛 주소→중간 주소→새 주소처럼 redirect가 줄줄이 이어지기 쉽습니다. 네이버는 연속 redirect를 5회 넘기지 않도록 권장합니다. 자기 자신으로 계속 돌아오는 무한 redirect는 아예 수집하지 않습니다. 중간에 거치는 주소가 robots.txt에 막혀 있어도 수집이 안 될 수 있습니다. 브라우저 화면만 봐서는 알기 어려우니 개발자 도구로 확인하거나 기술 담당자에게 점검을 맡기세요.
