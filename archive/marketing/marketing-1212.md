---
id: marketing-1212
domain: marketing
claim: 홈페이지 메뉴나 글 목록의 링크를 자바스크립트 onClick으로만 만들면 네이버 검색로봇이 어느 주소인지 알 수 없어 안쪽 페이지를 수집하지
  못하므로, 링크는 <a href="전체 주소"> 형태의 표준 링크로 만들어야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: 페이지들의 링크 처리 시 자바스크립트만을 사용하면, 검색로봇이 어떤 URL 인지 정확하게 파악할 수 없어서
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
- 네이버SEO
- 링크
- 자바스크립트
- 색인
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1298
---
네이버 검색에 잡히는 내 홈페이지 문서 수가 적다면 페이지 안의 링크 방식을 확인하세요. <span onClick="javascript:goto(A)">처럼 자바스크립트 함수로만 이어진 링크는 검색로봇이 정확한 URL을 알 수 없습니다. 그러면 그 뒤에 있는 상품·후기·공지 페이지를 찾아가지 못합니다. <a href="http://www.A.com">처럼 표준 링크로 바꾸면 로봇이 안쪽 페이지까지 따라갈 수 있습니다. 콘텐츠 전체가 자바스크립트로만 불러와지는 구조인지도 함께 점검하세요.
