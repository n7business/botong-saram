---
id: ai-tools-1454
domain: ai-tools
claim: AI로 만든 웹페이지의 로딩 화면(스켈레톤)은 모양만 보고 넘기지 말고, 실제 카드와 높이가 같은지, 휴대폰과 PC 화면 폭에서 모두
  어긋나지 않는지 확인해야 데이터가 뜰 때 화면이 밀리지 않는다.
status: verified
evidence: observed
confidence: 0.65
sources:
- url: https://yozm.wishket.com/magazine/detail/4120/
  author: 핸디
  seen: '2026-12-24'
  quote: 실제 카드와 높이가 맞는지, 화면 폭이 바뀌어도 어긋나지 않는지는 결국 누군가 확인해야 합니다.
  source: 요즘IT
first_seen: '2026-12-24'
last_confirmed: '2026-12-24'
review_by: '2027-01-23'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 웹사이트
- 로딩화면
- CLS
- AI코딩
verified_by: 실무자 실측(단일 출처)
---
로딩 중 보이는 회색 자리 표시가 실제 내용보다 작으면, 내용이 뜨는 순간 아래쪽 버튼과 글이 밀려 내려갑니다. 한 B2B 사이트에서는 모바일 홈의 '더보기' 버튼이 162px 밀렸습니다. 실제 카드 크기를 재서 그리는 라이브러리 skullet을 넣고 일부 구조를 함께 바꾼 뒤에는 화면 밀림 지표(CLS)가 0.139에서 0으로 줄었습니다. AI에게 맡길 때는 '실제 카드와 같은 크기로 자리를 잡고, 모바일과 PC 폭에서 로딩 전후 위치를 비교해 달라'고 요청하세요. skullet은 아직 0.0.3 초기 버전이고, 수치는 API를 일부러 2초 늦춘 환경에서 조건마다 한 번씩 잰 값입니다.
