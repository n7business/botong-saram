---
id: marketing-1427
domain: marketing
claim: 페이지 내용을 모두 자바스크립트로 불러오거나 frame 태그로 감싸면 네이버 검색에 반영되지 않을 수 있으므로, 메인 페이지 같은 중요한
  내용은 일반 HTML로 보여 줘야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-10'
  quote: 페이지 내의 모든 콘텐츠가 자바스크립트로 로딩되는 구조인지 확인하세요.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-02-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 자바스크립트
- frame
- 홈페이지
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1627
---
네이버는 콘텐츠가 검색에 반영되지 않을 때 페이지 내용이 전부 자바스크립트로 로딩되는지, frame 태그로 감싸져 있는지 확인하라고 안내합니다. 대부분의 검색엔진은 표준 HTML 마크업으로 콘텐츠를 제공하는 것을 권장합니다. frame 태그는 문제를 일으키므로 메인 페이지 같은 중요한 페이지에는 쓰지 않는 것이 좋습니다. 소유 확인용 태그를 frame 안에 넣거나, 메인 페이지가 자바스크립트나 meta refresh로 redirect되면 웹마스터도구 소유 확인도 되지 않습니다.
