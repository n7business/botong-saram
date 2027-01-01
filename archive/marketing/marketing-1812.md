---
id: marketing-1812
domain: marketing
claim: 홈페이지 주소가 여러 번 연달아 넘어가면 네이버가 수집하지 못할 수 있으므로, 연속 redirect는 5회를 넘기지 않게 줄이고 중간
  주소도 모두 열려 있게 해야 합니다.
status: verified
evidence: policy
confidence: 0.86
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2027-01-02'
  quote: 연속해서 연결되는 리다이렉션 횟수는 최대 5회 이상을 넘기지 않는 것을 추천합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-03-03'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- redirect
- 홈페이지개편
verified_by: 공식 출처
---
홈페이지를 여러 번 개편하면 옛 주소가 다음 주소로, 다시 그다음 주소로 이어지는 일이 생깁니다. 연속 횟수가 검색로봇에 설정된 범위를 넘거나 자기 자신으로 무한 반복되면 네이버가 수집하지 않습니다. 가능하면 옛 주소에서 최종 주소로 한 번에 넘어가게 정리하세요. 처음과 마지막 주소가 정상이어도 중간 주소가 robots.txt로 막혀 있으면 수집되지 않을 수 있습니다. 브라우저 화면만으로는 확인하기 어려우므로 개발자 도구를 쓰거나 제작업체에 점검을 요청하세요.
