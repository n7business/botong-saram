---
id: marketing-1344
domain: marketing
claim: robots.txt를 설정할 때는 검색에 나오는 페이지가 쓰는 파비콘·자바스크립트·CSS 파일 경로도 그 페이지와 같은 규칙으로 두거나
  수집을 허용해야 합니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-08'
  quote: 이들 리소스 URL도 참조하는 웹 문서와 규칙을 동일하게 설정해주시거나 기본적으로 수집을 허용해주시도록 설정 부탁드립니다.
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
- robots.txt
- 파비콘
- CSS
- 자바스크립트
verified_by: 공식 출처
mentions: 1
---
네이버 검색로봇은 파비콘, 자바스크립트, CSS 파일을 웹 페이지의 일부로 보고 수집해 내용을 해석합니다. 페이지는 수집을 허용하면서 이 파일들이 있는 폴더만 robots.txt로 막으면, 로봇이 페이지를 웹마스터의 의도와 다르게 해석할 수 있습니다. 그래서 이런 파일 경로는 그것을 쓰는 페이지와 같은 규칙으로 맞추거나 기본적으로 허용해 두는 것이 안전합니다. 관리자 페이지처럼 실제로 막아야 할 URL 패턴만 Disallow에 넣으면 됩니다.
