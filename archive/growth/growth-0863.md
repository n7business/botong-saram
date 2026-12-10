---
id: growth-0863
domain: growth
claim: AI에 반복 업무를 맡길 때는 가장 비싼 모델에 통째로 맡기기보다 일의 순서와 형식 규칙은 정해진 프로그램에 두고 좁은 작업만 작은 모델에
  나눠 맡기는 방식을 검토해 볼 만하다. 한 입장 논문에서는 최상위 범용 에이전트가 이런 시스템보다 비용이 6.9배 들었지만 성공률 차이는 통계적으로
  확인되지 않았다.
status: candidate
evidence: observed
confidence: 0.4
sources:
- url: https://eopla.net/magazines/50132
  author: 웨이스 (Digibee 엔지니어 arXiv 입장 논문 해설)
  seen: '2026-12-11'
  quote: 범용 에이전트는 비용이 6.9배, 결과물을 만드는 시간이 2.2배 들었습니다.
  source: EO 플래닛
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI도입
- AI에이전트
- 비용절감
- 업무자동화
---
Digibee 엔지니어의 논문은 같은 업무 지식을 쓰는 두 방식을 비교했습니다. 하나는 Claude Opus 5.5가 스스로 순서를 정하는 범용 에이전트이고, 다른 하나는 코드가 순서를 정하고 Sonnet 5.5·Haiku 5.5에 일을 나눠 맡기는 시스템입니다. 조정에 쓰지 않은 32건에서 범용 에이전트는 비용 6.9배, 시간 2.2배가 들었고, 성공률 차이는 확인되지 않았습니다. 지시문으로 고치려던 결함은 되풀이됐지만 코드로 처리한 결함은 다시 나오지 않았다고 합니다. 작업이 끝났는지는 모델의 자체 평가가 아니라 검사기와 실제 실행 결과로 판정했습니다. 다만 투고 단계의 입장 논문이고, 저자가 직접 만든 시스템을 평가했으며, 표본이 32건이라 확정된 결론으로 보면 안 됩니다. 오류 수정처럼 판단이 필요한 일을 작은 모델에 맡기자 실패가 늘었다는 점도 함께 알아 두어야 합니다.
