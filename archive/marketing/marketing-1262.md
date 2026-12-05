---
id: marketing-1262
domain: marketing
claim: 홈페이지 첫 화면이 네이버에 나오지 않으면 그 페이지에 noindex 메타 태그가 들어 있는지, 주요 내용이 frame 태그 안에 있거나
  자바스크립트로만 불러오는 구조인지부터 확인해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-06'
  quote: noindex가 표기된 페이지는 검색 반영에서 제외됩니다.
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
- noindex
- frame
- 자바스크립트
verified_by: 공식 출처
mentions: 1
---
<meta name="robots" content="noindex">가 들어 있는 페이지는 검색 반영에서 빠집니다. 제작 중에 넣어 둔 태그를 오픈한 뒤에도 그대로 두는 경우가 많으니 해제해야 합니다. 첫 화면 같은 중요한 페이지를 frame 태그로 감싸거나 내용 전부를 자바스크립트로 불러오면 검색로봇이 내용을 제대로 읽지 못할 수 있습니다. 그러니 일반 HTML 태그로 만드는 것이 좋습니다. robots.txt와 방화벽이 네이버 검색로봇(Yeti)을 막고 있지 않은지도 함께 확인하세요.
