---
id: marketing-1625
domain: marketing
claim: robots.txt 규칙은 같은 호스트·프로토콜·포트에서만 효력이 있으므로, www 주소와 www 없는 주소, http와 https를
  함께 쓴다면 각각의 루트에서 robots.txt가 의도대로 응답하는지 확인해야 합니다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-16'
  quote: robots.txt 파일에 작성된 규칙은 같은 호스트, 프로토콜 및 포트 번호 하위의 페이지에 대해서만 유효합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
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
- https
verified_by: 공식 출처
mentions: 1
---
http://www.example.com/robots.txt에 적은 규칙은 http://example.com/이나 https://example.com/에는 적용되지 않습니다. 그래서 https로 옮겼거나 www 없는 주소도 열어 둔 사이트라면 한쪽 robots.txt만 고쳐서는 원하는 대로 수집되지 않을 수 있습니다. 주소를 대표 주소 하나로 통일하고, 그 주소의 루트에 robots.txt를 두는 것이 가장 간단합니다.
