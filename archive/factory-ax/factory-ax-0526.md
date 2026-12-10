---
id: factory-ax-0526
domain: factory-ax
claim: 로봇의 AI 연산을 공장 서버나 외부 컴퓨터에 맡기는 방식(추론 오프로딩)을 검토하는 제조 사업자는 통신이 조금만 늦어져도 작업 성공률이
  떨어진다는 점을 알고, 로봇 대수만큼 필요한 통신 지연과 영상 전송 대역폭을 감당할 수 있는 통신망을 함께 설계해야 한다.
status: verified
evidence: observed
confidence: 0.55
sources:
- url: https://www.hellot.net/news/article.html?no=117093
  author: 최재규 기자(헬로티)
  seen: '2026-12-11'
  quote: 편도 평균 10ms의 추가 통신 지연을 적용하자 작업 성공률은 70%로 하락했다.
  source: 헬로티
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-03-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 피지컬AI
- 추론오프로딩
- 통신망
- 에지AI
- 모바일로봇
verified_by: 실무자 실측(단일 출처)
---
로봇에 무거운 연산 장치를 달지 않고 외부 서버에 판단을 맡기면, 배터리로 움직이는 로봇은 사용 시간을 몇 시간 늘릴 수 있다는 추산이 나왔습니다. 하지만 같은 연구에서 통신 지연을 편도 평균 10ms 더하자 물건 전달 작업 성공률이 80%에서 70%로 떨어졌습니다. 로봇 한 대에 달린 카메라 3대의 영상을 손실 없이 보내는 데에도 상향 대역폭이 약 100Mbps 필요했습니다. 영상을 압축하면 6.5~12Mbps로 줄일 수 있지만 성공률도 함께 떨어졌습니다. 즉각적인 동작 판단은 로봇 안에서 하고, 작업 계획처럼 무거운 판단만 서버에 맡기는 분업 구조인지 공급사에 확인하는 편이 좋습니다. 이 수치는 연구실 실험 한 건의 결과입니다.
