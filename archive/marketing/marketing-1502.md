---
id: marketing-1502
domain: marketing
claim: 서버 부하 때문에 네이버 검색로봇을 잠시 막아야 한다면 robots.txt로 막지 말고 웹마스터도구 수집 설정에서 트래픽 제한량을 최소로
  지정해야 합니다. robots.txt로 막으면 그 기간에 이미 수집된 문서가 검색에서 빠질 수 있습니다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-redirect
  author: 네이버 서치어드바이저
  seen: '2026-12-12'
  quote: robots.txt로 검색로봇을 차단하는 방법도 있지만 이 경우 해당 기간 동안에 수집된 사이트 내의 문서는 네이버 검색에서 제외될
    수 있습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-02-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 웹마스터도구
- 트래픽제한
- robots.txt
verified_by: 공식 출처
mentions: 1
---
이벤트 트래픽이나 서버 성능 문제로 검색로봇 접근을 잠시 줄여야 할 때가 있습니다. 이때 robots.txt로 막으면 해당 기간 동안 사이트 안의 문서가 네이버 검색에서 제외될 수 있습니다. 네이버는 일시 차단에는 웹마스터도구 수집 설정의 '트래픽 제한'을 최소로 설정하는 방법을 권합니다. 문제가 풀리면 제한을 원래대로 돌려 두세요.
