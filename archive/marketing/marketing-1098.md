---
id: marketing-1098
domain: marketing
claim: 서버 부하 때문에 네이버 검색로봇을 잠시 막아야 할 때는 robots.txt로 차단하지 말고 웹마스터도구 수집 설정에서 트래픽 제한량을
  최소로 지정해야 합니다. robots.txt로 막으면 그동안 수집돼 있던 문서가 검색에서 빠질 수 있습니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-11-28'
  quote: 웹마스터도구의 수집 설정에서 트래픽 제한량을 최소로 지정하는 것을 권장합니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-11-28'
last_confirmed: '2026-11-28'
review_by: '2027-01-27'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 웹마스터도구
- robots.txt
- 트래픽제한
verified_by: 공식 출처
merged_into: marketing-0999
---
사이트 성능이나 내부 사정으로 네이버 검색로봇의 접근을 일시적으로 줄여야 하는 경우가 있습니다. 이때 네이버는 웹마스터도구의 수집 설정에서 트래픽 제한을 쓰라고 권장합니다. robots.txt로 차단하면 그 기간 동안 사이트 안의 문서가 네이버 검색에서 제외될 수 있습니다. 잠깐 막는 것과 영구히 막는 것은 다른 도구로 처리하세요.
