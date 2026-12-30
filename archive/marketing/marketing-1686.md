---
id: marketing-1686
domain: marketing
claim: 홈페이지의 메뉴와 버튼 링크를 자바스크립트로만 만들면 네이버 검색로봇이 안쪽 페이지 주소를 알 수 없으므로, <a href="주소">
  형식의 일반 링크로 만들어야 합니다.
status: merged
evidence: policy
confidence: 0.92
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-30'
  quote: 검색로봇은 해당 링크의 정확한 URL을 파악할 수 없음
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- 홈페이지
- 내부링크
- nofollow
merged_into: marketing-1601
---
네이버 검색로봇은 페이지 안의 링크를 따라가며 다른 페이지를 찾습니다. onClick 같은 자바스크립트 함수로만 이동하게 만든 메뉴는 로봇이 정확한 주소를 파악하지 못합니다. 네이버에 반영된 페이지 수가 실제보다 적다면 메뉴와 버튼이 <a href="주소"> 형식인지 제작업체에 확인하세요. 페이지에 <meta name="robots" content="nofollow">가 있어도 그 페이지의 링크를 수집하지 않으므로, 의도한 설정이 아니라면 지워야 합니다.
