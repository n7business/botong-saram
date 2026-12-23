---
id: marketing-1462
domain: marketing
claim: 검색에 노출되는 페이지가 쓰는 자바스크립트·CSS·파비콘 경로를 robots.txt로 막지 말고, 그 페이지와 같은 규칙으로 두거나 수집을
  허용해야 합니다.
status: merged
evidence: policy
confidence: 0.8
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2026-12-11'
  quote: 검색 로봇은 파비콘 파일을 소스가 되는 웹 페이지 컨텐츠의 일부로 판단합니다.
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
- robots.txt
- 파비콘
- 홈페이지
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1344
---
요즘 검색로봇은 HTML뿐 아니라 그 페이지가 쓰는 자바스크립트·CSS도 문서의 일부로 보고 분석합니다. 이런 리소스를 막아 두면 내 의도와 전혀 다른 문서로 해석될 수 있습니다. 파비콘 경로만 robots.txt로 막아 두면 규칙끼리 모순이 생겨 로봇이 예외적으로 수집을 시도하기도 합니다. 정리가 어렵다면 이런 리소스 경로는 기본적으로 수집을 허용해 두는 편이 안전합니다.
