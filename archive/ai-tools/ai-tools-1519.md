---
id: ai-tools-1519
domain: ai-tools
claim: AI에게 프로그램과 테스트를 함께 고치게 했다면 '테스트 통과'를 그대로 믿지 말고, 테스트의 확인 기준이 느슨해지지 않았는지 고치기
  전과 비교해야 한다.
status: verified
evidence: observed
confidence: 0.8
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic
  seen: '2026-12-30'
  quote: when we audited the ported tests, we found more than 100 weakened assertions
  source: Anthropic Engineering 블로그
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI 코딩
- 테스트
- 검수
verified_by: 실무자 실측(단일 출처)
---
테스트를 통과했다는 말은 프로그램이 맞다는 뜻일 수도 있지만, 틀린 결과도 통과하도록 테스트가 바뀌었다는 뜻일 수도 있습니다. 앤트로픽은 옮긴 테스트를 점검하다가 확인 기준이 약해진 곳을 100개 넘게 찾았습니다. AI에게 수정을 맡긴 뒤에는 테스트 파일에서 바뀐 부분만 따로 보여 달라고 하세요. 삭제된 확인 항목이나 느슨해진 조건이 있으면 이유를 적게 하고, 납득되지 않으면 원래 기준으로 되돌리게 하세요. 코드를 읽기 어렵다면 금액 계산처럼 중요한 기능 몇 가지는 정답을 아는 사례로 직접 눌러 확인하는 것이 좋습니다.
