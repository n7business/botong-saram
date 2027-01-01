---
id: marketing-1813
domain: marketing
claim: 홈페이지의 robots.txt에서 자바스크립트·CSS·파비콘 파일 경로를 막아 두면 네이버가 페이지를 의도와 다르게 해석할 수 있으므로,
  검색에 노출할 페이지와 똑같이 수집을 허용해야 합니다.
status: verified
evidence: policy
confidence: 0.87
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-robots
  author: 네이버 서치어드바이저
  seen: '2027-01-02'
  quote: 이들 리소스 URL도 참조하는 웹 문서와 규칙을 동일하게 설정해주시거나 기본적으로 수집을 허용해주시도록 설정 부탁드립니다.
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-03-03'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버검색
- robots.txt
- 파비콘
- CSS
verified_by: 공식 출처
---
네이버 검색로봇은 HTML 문서뿐 아니라 그 안에 포함된 자바스크립트와 CSS 파일도 페이지의 일부로 봅니다. 이 파일들을 읽지 못하면 페이지가 만든 사람의 의도와 전혀 다른 문서로 해석될 수 있습니다. robots.txt에 이런 파일이 든 폴더가 Disallow로 적혀 있는지 확인하고, 있다면 허용으로 바꾸세요. 검색 결과에 표시되는 파비콘도 문서와 똑같이 허용해야 합니다. 수정한 뒤에는 웹마스터도구의 robots.txt 도구에서 수집 요청을 누르고 주요 페이지의 수집 가능 여부를 테스트하세요.
