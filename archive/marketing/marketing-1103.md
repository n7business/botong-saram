---
id: marketing-1103
domain: marketing
claim: 광고용·링크 미리보기용 같은 특수 로봇은 robots.txt 규칙을 따르지 않을 수 있으므로, 고객 개인정보처럼 외부에 나가면 안 되는
  페이지는 robots.txt 수집 금지만 믿지 말고 로그인 같은 다른 방법으로 막아야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-28'
  quote: 이 설정 외에 로그인 기능 등 다른 방법을 통하여 보호하거나 다른 차단 방법을 사용해야 합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-11-28'
last_confirmed: '2026-11-28'
review_by: '2027-01-27'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- robots.txt
- 개인정보
- 홈페이지보안
- 네이버
- SEO
verified_by: 공식 출처
merged_into: marketing-1211
---
robots.txt는 검색로봇에게 수집 허용 여부를 알려 주는 권고 규칙입니다. 접근 자체를 막아 주지는 못합니다. 네이버는 광고주 정보 수집 로봇(Ads-Naver)이나 블로그 링크 미리보기 로봇(Blueno) 같은 특수 용도 로봇이 robots.txt 규칙을 참조하지 않거나 완벽하게 지키지 않을 수 있다고 밝힙니다. 관리자 페이지나 신청서 접수 페이지처럼 개인정보가 담긴 곳은 로그인 기능 등으로 보호하세요. robots.txt의 Disallow는 그와 함께 쓰는 보조 수단입니다.
