---
id: marketing-1569
domain: marketing
claim: 네이버 웹마스터도구 사이트 등록은 호스트 단위(www.내도메인.com, blog.내도메인.com)로만 되고 하위 경로는 등록할 수 없으며,
  소유 확인이 안 되면 메인 페이지가 자바스크립트나 meta refresh로 redirect되는지, 확인 태그가 frame 안에 있는지, 방화벽이
  검색로봇을 막는지 확인해야 합니다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2026-12-14'
  quote: 사이트 등록은 호스트 단위만 지원합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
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
verified_by: 공식 출처
mentions: 1
---
웹마스터도구에는 www.mysite.com이나 blog.mysite.com 같은 호스트 단위로만 사이트를 등록할 수 있고, mysite.com/myid 같은 하위 경로는 등록할 수 없습니다. 소유 확인은 HTML meta 태그를 넣거나 HTML 파일을 올려서 합니다. 메인 페이지가 자바스크립트나 meta refresh로 redirect되면 소유 확인을 지원하지 않으므로 HTTP redirect로 바꿔야 합니다. 확인용 태그는 frame 태그 밖에 넣으세요. 방화벽이 네이버 로봇을 막고 있거나 업로드한 확인용 HTML 파일이 손상돼도 소유 확인이 안 됩니다. HTML을 고칠 권한이 없다면 제작업체에 요청하세요.
