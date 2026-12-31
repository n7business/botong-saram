---
id: ai-tools-1562
domain: ai-tools
claim: 파일 이름 바꾸기나 엑셀 합계처럼 규칙이 정해진 반복 업무는 AI에게 매번 직접 시키지 말고, '이 일을 하는 짧은 코드를 만들어 줘.
  실행은 내가 할게'라고 부탁해 그 코드를 계속 돌려야 토큰이 들지 않는다.
status: merged
evidence: observed
confidence: 0.8
sources:
- url: https://www.youtube.com/watch?v=6hnfj-wT5j8
  author: 코드깎는노인
  seen: '2026-12-30'
  quote: 이 일을 하는 짧은 코드를 만들어 줘. 실행은 내가 할게.
  source: 코드깎는노인
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 토큰 절약
- 자동화
- 클로드 코드
- 반복 업무
verified_by: 실무자 실측(단일 출처)
merged_into: ai-tools-1563
---
AI에게 말로 시키면 단계를 넘어갈 때마다 긴 설명서와 앞 작업을 다시 읽어 간단한 일에도 토큰이 많이 듭니다. 한 실험에서는 보고서 파일 5개의 이름 앞에 날짜를 붙여 옮기는 데 약 86,000토큰을 읽었습니다. 같은 일을 하는 짧은 코드를 만들어 달라고 하면 처음 한 번만 비슷한 양이 들고, 이후에는 코드만 실행하므로 토큰이 들지 않습니다. 받은 코드는 파일로 저장해 두고, 실행 방법을 모르면 AI에게 물어보면 됩니다. 실제 파일에 쓰기 전에 복사본으로 먼저 돌려 결과를 확인하세요.
