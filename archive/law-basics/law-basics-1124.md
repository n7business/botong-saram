---
id: law-basics-1124
domain: law-basics
claim: 고객정보를 조회하는 API에 권한 인증 절차를 두지 않으면 안전조치 의무 위반으로 과징금과 처분 사실 공표명령을 받을 수 있다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12759
  author: 개인정보보호위원회
  seen: '2026-12-25'
  quote: API의 권한 인증 절차를 마련하지 않아 정당한 권한이 없는 자가 개인정보처리시스템에 접근하여
  source: 개인정보보호위원회
first_seen: '2026-12-25'
last_confirmed: '2026-12-25'
review_by: '2027-06-23'
supersedes: null
superseded_by: null
experiment: null
law_ref:
  law: 개인정보 보호법
  article: 제29조
  effective: '2026-12-25'
contributor: null
tags:
- 개인정보
- API
- 접근통제
- 과징금
- 안전조치
verified_by: 공식 출처
---
개인정보보호위원회는 2026년 12월 23일 델인터내셔널에 과징금 6억 3,400만 원과 공표명령을 의결했습니다. 해커가 탈취한 계정과 그 계정으로 새로 만든 계정으로 포털에 접속한 뒤, 제품 정보 조회 API를 호출해 16,420명의 보증 관련 개인정보를 조회하고 내려받은 사건입니다. API에 권한 인증 절차가 없어 정당한 권한이 없는 사람도 개인정보를 볼 수 있었던 점이 위반으로 확인됐습니다. 자체 쇼핑몰, 예약 시스템, 앱을 외주로 만들었다면 개발사에 로그인한 사람이 자기 권한 안의 정보만 조회하도록 API가 막혀 있는지 물어보고 답을 기록해 두세요. 과징금 액수는 이 사건의 금액이며 사업자마다 다릅니다.
