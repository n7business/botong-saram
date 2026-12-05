---
id: marketing-1211
domain: marketing
claim: robots.txt로 수집을 막아도 광고·링크 미리보기용 로봇 등은 이를 따르지 않을 수 있으므로, 고객 개인정보나 관리자 페이지처럼
  외부에 노출되면 안 되는 내용은 로그인 등 다른 방법으로 보호해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: 개인 정보를 포함하여 외부에 노출되면 안 되는 콘텐츠의 경우 이 설정 외에 로그인 기능 등 다른 방법을 통하여 보호하거나 다른 차단
    방법을 사용해야 합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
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
- 네이버SEO
verified_by: 공식 출처
mentions: 1
---
robots.txt는 검색로봇에게 수집 허용 여부를 알리는 권고일 뿐 접근을 막는 잠금장치가 아닙니다. 네이버도 광고주 정보 수집(Ads-Naver)이나 링크 미리보기(Blueno) 같은 특수 용도의 로봇은 robots.txt 규칙을 참조하지 않거나 완벽하게 지키지 않을 수 있다고 밝힙니다. 예약자 명단, 상담 신청 내역, 관리자 화면처럼 개인정보가 담긴 페이지는 robots.txt에서 Disallow로 막는 것과 별개로 반드시 로그인 뒤에만 보이게 하세요.
