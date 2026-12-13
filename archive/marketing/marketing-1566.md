---
id: marketing-1566
domain: marketing
claim: robots.txt로 파비콘이나 자바스크립트·CSS 파일 경로를 막지 말고, 이런 파일은 그것을 쓰는 웹페이지와 같은 규칙을 적용하거나
  수집을 허용해야 합니다.
status: merged
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-14'
  quote: 이들 리소스 URL도 참조하는 웹 문서와 규칙을 동일하게 설정해주시거나 기본적으로 수집을 허용해주시도록
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
review_by: null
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
merged_into: marketing-1462
---
네이버 검색로봇은 파비콘, 자바스크립트, CSS를 웹페이지의 일부로 보고, 이런 파일까지 분석해야 페이지를 제대로 해석할 수 있습니다. 페이지는 수집을 허용하면서 이런 파일 경로만 막으면 규칙이 서로 맞지 않습니다. 이 경우 로봇이 예외적으로 규칙을 무시하고 수집하려 하거나, 페이지가 사장님 의도와 다르게 해석될 수 있습니다. robots.txt를 만들 때는 이런 파일 경로가 Disallow에 걸려 있지 않은지 확인하세요.
