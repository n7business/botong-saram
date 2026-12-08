---
id: marketing-1340
domain: marketing
claim: 가게 홈페이지를 네이버 웹마스터도구에 등록할 때는 호스트 단위 주소(www.mysite.com, blog.mysite.com)로 등록해야
  하며, 첫 화면이 자바스크립트나 meta refresh로 다른 주소로 넘어가거나 소유 확인 태그가 frame 안에 있으면 소유 확인이 되지 않습니다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-08'
  quote: 사이트 등록은 호스트 단위만 지원합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-02-06'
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
---
네이버 서치어드바이저 웹마스터도구에 사이트를 등록하고 소유 확인을 해야 검색 반영 상황을 관리할 수 있습니다. 등록은 www.mysite.com이나 blog.mysite.com 같은 호스트 단위로만 되고, www.mysite.com/myid처럼 하위 경로로는 등록되지 않습니다. 소유 확인은 HTML meta 태그를 넣거나 확인용 HTML 파일을 올리는 방법으로 합니다. 첫 화면이 자바스크립트나 meta refresh로 다른 주소로 넘어가면 확인이 되지 않으니 HTTP redirect로 바꿔야 합니다. 확인용 태그를 frame 태그 안에 넣었거나 방화벽이 네이버 검색로봇을 막고 있어도 확인에 실패합니다. HTML을 직접 고칠 수 없다면 홈페이지 제작업체에 요청하면 됩니다.
