---
id: marketing-1158
domain: marketing
claim: robots.txt 규칙은 같은 호스트·프로토콜·포트에만 적용되므로, www가 붙은 주소에 둔 robots.txt가 www 없는 주소나
  https 주소에도 적용될 거라고 생각하면 안 됩니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-30'
  quote: http://www.example.com/robots.txt의 내용은 http://example.com/ 와 https://example.com/에는
    적용되지 않습니다.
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
- robots.txt
- 호스트
- https
verified_by: 공식 출처
merged_into: marketing-1263
---
http://www.example.com/robots.txt에 적은 규칙은 http://example.com/ 이나 https://example.com/ 에는 적용되지 않습니다. 홈페이지가 여러 주소로 열려 있다면 주소마다 robots.txt가 따로 필요합니다. 그렇지 않으면 막으려던 관리자·개인정보 페이지가 다른 주소로 수집되거나, 반대로 열어 두려던 페이지가 막힐 수 있습니다. 가장 간단한 방법은 대표 주소 하나로 301 redirect를 걸어 모으고, 그 주소의 robots.txt를 관리하는 것입니다.
