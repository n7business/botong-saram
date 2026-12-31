---
id: marketing-1770
domain: marketing
claim: 네이버 웹마스터도구에 낸 사이트맵과 RSS 안의 링크가 상대 경로이거나 등록한 사이트와 주소가 다르면 수집되지 않으므로, 등록한 주소와
  일치하는 전체 주소로 적어야 합니다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-intro
  author: 네이버 서치어드바이저
  seen: '2027-01-01'
  quote: 링크의 호스트가 등록된 사이트와 일치하지 않는 경우 수집을 진행하지 않습니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-03-02'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- SEO
- 사이트맵
- RSS
- 웹마스터도구
verified_by: 공식 출처
---
사이트맵과 RSS를 제출했는데도 네이버에 나오는 페이지 수가 적다면 파일 안의 링크부터 확인하세요. '/menu'처럼 앞부분을 생략한 상대 경로가 아니라 'http://www.example.com/menu'처럼 전체 주소로 적혀 있어야 합니다. 링크의 호스트도 웹마스터도구에 등록한 사이트와 같아야 합니다. 예를 들어 www를 붙인 주소로 등록했다면 파일 안의 링크에도 www가 있는지 보세요. RSS에는 최신글의 본문 전체를 담는 것이 네이버의 안내입니다.
