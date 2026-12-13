---
id: marketing-1461
domain: marketing
claim: robots.txt가 일반 텍스트가 아니라 HTML 문서로 응답되면 안에 규칙을 적어 두었어도 네이버가 robots.txt가 없는 것(모두
  허용)으로 볼 수 있으므로, 막아야 할 페이지가 있다면 text/plain으로 응답되는지 확인해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: robots.txt가 없음 (모두 허용)으로 해석될 수도 있습니다.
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
- robots.txt
- 홈페이지
verified_by: 공식 출처
merged_into: marketing-1562
---
일부 홈페이지 빌더나 서버 설정에서는 robots.txt 주소를 열면 HTML 페이지가 돌아옵니다. 이러면 Disallow 규칙을 적어 두어도 네이버는 모두 허용으로 해석할 수 있어 관리자 페이지 같은 곳이 수집될 위험이 있습니다. 웹마스터도구의 robots.txt 도구로 수집과 검증을 해 보고, 파일을 고친 뒤에는 수집 요청을 눌러 바로 알리세요. 개인정보 페이지는 robots.txt만 믿지 말고 로그인으로도 보호해야 합니다.
