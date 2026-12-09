---
id: ai-tools-1092
domain: ai-tools
claim: 클로드 코드 클라우드 예약 작업은 정해진 시간뿐 아니라 API 호출이나 깃허브 이벤트가 생길 때도 실행되게 할 수 있으므로, '주문이
  들어오면'·'PR이 합쳐지면' 같은 조건에 맞춰 돌릴 일은 이것으로 걸어 두면 된다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-09'
  quote: They can also trigger on API calls or GitHub events.
  source: Claude Code 공식 문서
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 예약 작업
- 자동화
- github
verified_by: 공식 출처
---
클라우드 예약 작업(예전 이름: 루틴)은 클라우드에서 돌아가므로 내 컴퓨터가 꺼져 있어도 실행됩니다. 정해진 시간 외에 API 호출이나 깃허브 이벤트도 실행 조건으로 걸 수 있습니다. 웹, 데스크톱 앱, 또는 CLI의 '/schedule' 명령으로 만들 수 있습니다. 세션 하나 안에서 잠깐 반복해 확인만 하면 되는 일은 '/loop'를 쓰면 됩니다.
