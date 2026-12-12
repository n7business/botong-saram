---
id: ai-tools-1266
domain: ai-tools
claim: 팀명처럼 사람이 손으로 입력한 값으로 피벗 집계를 하면 띄어쓰기 한 칸 차이로 같은 팀이 둘로 나뉠 수 있으므로, 집계 전에 표기를 통일하거나
  기준을 정해야 한다.
status: verified
evidence: observed
confidence: 0.7
sources:
- url: https://www.youtube.com/watch?v=CUZkOXG6LBo
  author: 라핀
  seen: '2026-12-13'
  quote: 팀명처럼 사람이 입력한 값은 표기 차이로 집계가 갈릴 수 있다.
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
- 피벗
- 데이터 정리
- 표기 통일
verified_by: 실무자 실측(단일 출처)
---
피벗으로 담당 팀별 건수를 세었더니 띄어 쓴 '오픈마켓 팀'이 1건짜리 별도 팀으로 잡혔다. 클로드는 이 표기 차이를 같은 팀으로 합쳐 셌지만, 피벗은 글자가 다르면 다른 값으로 센다. 사람이 입력한 항목으로 집계하기 전에는 고유값 목록을 한 번 열어 비슷한 표기가 섞여 있지 않은지 확인한다. AI에게 맡길 때는 '띄어쓰기가 달라도 같은 팀으로'처럼 처리 기준을 적는다.
