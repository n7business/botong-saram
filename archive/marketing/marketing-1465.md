---
id: marketing-1465
domain: marketing
claim: 네이버 웹마스터도구에서 사이트 소유 확인이 안 될 때는 메인 페이지가 자바스크립트나 meta refresh로 redirect되는지, 확인용
  태그가 frame 안에 들어 있는지, 방화벽이 검색로봇을 막는지 확인해야 합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: HTTP redirect 방식을 사용해 주세요.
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
- 웹마스터도구
- 소유확인
- 홈페이지
verified_by: 공식 출처
merged_into: marketing-1569
---
웹마스터도구에 사이트를 등록하려면 meta 태그나 HTML 파일 업로드로 소유를 확인해야 합니다. 등록은 www.내주소처럼 호스트 단위로만 됩니다. 메인 페이지가 자바스크립트나 meta refresh로 이동하면 소유 확인이 지원되지 않으므로 HTTP redirect로 바꿔야 합니다. 확인용 태그를 frame 태그 안에 넣으면 인식되지 않으니 frame 밖에 넣어야 합니다. HTML을 직접 고칠 권한이 없다면 홈페이지 제작업체에 이 내용을 그대로 전달해 처리를 요청하세요.
