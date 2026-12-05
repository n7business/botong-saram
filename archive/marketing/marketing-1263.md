---
id: marketing-1263
domain: marketing
claim: robots.txt는 홈페이지 맨 위 경로에 일반 텍스트 파일로 두어야 합니다. HTML로 응답하면 규칙이 무시돼 '모두 허용'으로,
  서버 오류(5xx)가 나면 '모두 막음'으로 처리될 수 있습니다. 또 www 주소의 robots.txt는 www가 없는 주소나 https 주소에는
  적용되지 않습니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: http://www.example.com/robots.txt의 내용은 http://example.com/ 와 https://example.com/에는
    적용되지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- robots.txt
- HTTP응답코드
verified_by: 공식 출처
mentions: 1
---
robots.txt는 http://www.example.com/robots.txt처럼 루트에 두고 text/plain으로 열리게 해야 합니다. 이 파일이 HTML 문서로 반환되면 그 안에 규칙이 있어도 robots.txt가 없는 것으로, 즉 모두 허용으로 해석될 수 있습니다. 반대로 서버 오류(5xx)가 나면 '모두 허용하지 않음'으로 해석됩니다. 404처럼 파일이 없을 때는 모두 허용으로 봅니다. 규칙은 같은 호스트·프로토콜·포트에만 적용되므로 www/비www, http/https를 함께 쓴다면 각 주소에서 robots.txt가 제대로 열리는지 확인해야 합니다. 웹마스터도구의 robots.txt 도구로 검증하고 수집 요청을 할 수 있습니다.
