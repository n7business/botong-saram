---
id: marketing-1162
domain: marketing
claim: redirect가 연달아 이어지면 네이버 검색로봇이 수집하지 못할 수 있으므로 연속 redirect는 5회를 넘기지 말고, 처음과 마지막
  주소가 정상이어도 중간 주소 하나라도 막히면 수집이 안 될 수 있으니 거치는 주소를 모두 robots.txt에서 허용하며, 홈페이지 개편 뒤 한동안은
  기존에 검색에 나오던 옛 주소의 redirect도 유지해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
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
- redirect
- 사이트개편
verified_by: 공식 출처
mentions: 1
---
주소가 A→B→C처럼 줄줄이 이동하며 로봇에 정해진 횟수를 넘기거나, 자기 자신으로 끝없이 되돌아오면 검색로봇은 그 페이지를 수집하지 않습니다. 네이버는 연속 redirect를 5회 넘게 쓰지 않기를 권합니다. 처음 주소와 최종 주소가 수집 가능해도 중간 주소 하나가 robots.txt로 막혀 있으면 수집이 안 될 수 있습니다. 최종 도착 주소도 실제로 있는 정상 페이지여야 합니다. 브라우저로 눈으로 보기만 해서는 확인하기 어려우니 개발자 도구를 쓰거나 기술 담당자에게 점검을 맡기세요.
