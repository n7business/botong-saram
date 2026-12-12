---
id: marketing-1391
domain: marketing
claim: robots.txt로 막아도 광고·링크 미리보기용 로봇 등은 규칙을 지키지 않을 수 있으므로, 손님 개인정보처럼 외부에 나가면 안 되는
  페이지는 robots.txt만 믿지 말고 로그인 같은 다른 방법으로 보호해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-09'
  quote: 개인 정보를 포함하여 외부에 노출되면 안 되는 콘텐츠의 경우 이 설정 외에 로그인 기능 등 다른 방법을 통하여 보호하거나
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-02-07'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- robots.txt
- 개인정보
- 보안
- 홈페이지
verified_by: 공식 출처
merged_into: marketing-1211
---
robots.txt는 검색로봇에게 수집해도 되는 범위를 알려 주는 권고일 뿐입니다. 광고주 정보 수집이나 링크 미리보기 생성처럼 특수한 용도의 로봇은 이 규칙을 참조하지 않거나 완벽히 지키지 않을 수 있습니다. 관리자 페이지와 개인정보 페이지는 robots.txt에서 수집 금지로 설정하되, 로그인 등 별도의 차단 장치를 함께 두어야 합니다. 또 robots.txt에서 모든 페이지를 Disallow로 막으면 사이트 전체가 검색에 나오지 않습니다. 수집하면 안 되는 주소 패턴만 골라서 지정하세요.
