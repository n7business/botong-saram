---
id: marketing-1422
domain: marketing
claim: robots.txt 규칙은 주소의 호스트와 프로토콜이 똑같을 때만 적용되므로, www가 있는 주소와 없는 주소, http와 https를
  함께 쓴다면 각 주소마다 robots.txt를 따로 확인해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-10'
  quote: http://www.example.com/robots.txt의 내용은 http://example.com/ 와 https://example.com/에는
    적용되지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-02-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- robots.txt
- 도메인
verified_by: 공식 출처
merged_into: marketing-1536
---
robots.txt에 적은 규칙은 같은 호스트, 같은 프로토콜, 같은 포트 번호 아래의 페이지에만 적용됩니다. 예를 들어 http://www.example.com/robots.txt의 규칙은 http://example.com/이나 https://example.com/에는 적용되지 않습니다. 여러 주소로 접속되는 홈페이지라면 대표 주소 하나로 301 redirect해 두는 것이 가장 깔끔합니다. 그렇게 할 수 없다면 주소마다 robots.txt가 의도대로 설정되어 있는지 점검해야 합니다.
