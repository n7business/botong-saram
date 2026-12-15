---
id: marketing-1536
domain: marketing
claim: robots.txt 규칙은 같은 호스트·프로토콜·포트에만 적용되므로, www가 있는 주소와 없는 주소, http와 https를 모두 쓴다면
  주소마다 robots.txt를 따로 확인해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-13'
  quote: robots.txt 파일에 작성된 규칙은 같은 호스트, 프로토콜 및 포트 번호 하위의 페이지에 대해서만 유효합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-13'
last_confirmed: '2026-12-13'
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
merged_into: marketing-1625
---
네이버는 http://www.example.com/robots.txt의 내용이 http://example.com/과 https://example.com/에는 적용되지 않는다고 안내합니다. 그래서 한쪽에만 차단 규칙을 넣으면 다른 주소로는 관리자 페이지 등이 그대로 수집될 수 있습니다. 반대로 한쪽만 열어 두면 다른 주소는 막힐 수 있습니다. robots.txt는 반드시 사이트 루트에 두고 일반 텍스트로 응답하게 하세요. 가장 확실한 방법은 대표 주소 하나로 301 redirect하는 것입니다.
