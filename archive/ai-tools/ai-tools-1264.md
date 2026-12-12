---
id: ai-tools-1264
domain: ai-tools
claim: 매주 반복하는 엑셀 집계를 AI에게 맡길 때는 요청 끝에 무엇을 1건으로 셀지, 표기가 다른 값과 새 예외 상태, 합계 줄은 어떻게 처리할지
  기준을 적어야 주마다 숫자가 같은 기준으로 나온다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.youtube.com/watch?v=CUZkOXG6LBo
  author: 라핀
  seen: '2026-12-13'
  quote: 30건은 무엇을 한 건으로 세느냐에서 갈렸습니다.
  source: 직장인 AI 업무 자동화 | 라핀
first_seen: '2026-12-13'
last_confirmed: '2026-12-13'
review_by: '2027-01-12'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 엑셀
- 집계 기준
- 프롬프트
- 주간 보고
- 클로드
verified_by: 실무자 실측(단일 출처)
---
기준 없이 '지난주랑 똑같이'라고만 요청하자 클로드가 이렇게 물었다. 지난주에 없던 '부분 취소' 상태 5건을 넣으면 178건, 빼면 173건인데 어느 쪽으로 할지였다. 기준이 비어 있으면 새 상태가 나올 때마다 숫자가 갈린다는 뜻이다. 그래서 요청에 '건수는 주문 번호 하나를 한 건으로, 띄어쓰기가 달라도 같은 팀으로, 부분 취소는 출고 완료로, 맨 아래 합계 줄은 빼고'라고 적었다. 그러자 AI가 되묻지 않았고, 지난주 168건과 이번 주 178건이 같은 요청으로 나왔다. 이 기준 문장은 저장해 두고 매주 같은 문장을 붙인다.
