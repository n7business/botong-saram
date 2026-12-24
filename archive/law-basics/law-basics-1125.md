---
id: law-basics-1125
domain: law-basics
claim: 고객정보 시스템에 평소보다 훨씬 많은 조회가 몰리는데도 탐지하거나 대응하지 않으면 안전조치 의무 위반 판단의 근거가 될 수 있으므로,
  조회량 한도와 이상 알림을 설정해 두어야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12759
  author: 개인정보보호위원회
  seen: '2026-12-25'
  quote: 평상시보다 최대 10만 배나 많은 API 호출 트래픽이 발생했음에도 한 달 넘도록 이를 탐지하거나 대응하지 않은 사실이 있다.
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
- 이상행위 탐지
- API
- 안전조치
verified_by: 공식 출처
---
델인터내셔널 사건에서는 평상시보다 최대 10만 배 많은 API 호출이 발생했는데도 한 달 넘게 탐지하거나 대응하지 않은 점이 지적됐습니다. 개인정보보호위원회는 API에 적절한 임계치를 설정하고, 비정상적인 대량 조회를 신속하게 탐지·차단하라고 당부했습니다. 쓰고 있는 쇼핑몰 솔루션이나 서버에 호출 횟수 제한, 대량 다운로드 알림, 접속기록 확인 기능이 있는지 살펴보세요. 직접 설정하기 어렵다면 개발사나 호스팅 업체에 설정을 요청하세요. 알림은 실제로 확인할 담당자를 정해 두어야 쓸모가 있습니다.
