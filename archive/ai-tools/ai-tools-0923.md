---
id: ai-tools-0923
domain: ai-tools
claim: AI로 수수료·정산 계산기를 만들었다면 배포 전에 별도로 짠 독립 계산 스크립트와 실제 화면 계산 결과를 1,000원~100만 원 경계값을
  포함한 여러 가격에서 교차 대조해야 한다. 한 건이라도 다르면 배포하지 말아야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://www.gpters.org/vibe-coding/post/커미션-작가용-계산기를-혼자-만들면서-ios-사파리무료-한도수수료-검산에-세-번-넘어진-기록-mx2zi9zg
  author: 냥손
  seen: '2026-12-01'
  quote: 불일치가 0건이 될 때까지 배포하지 않았습니다.
  source: 지피터스 GPTers
first_seen: '2026-12-01'
last_confirmed: '2026-12-01'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 수수료계산기
- 검산
- 원천징수
---
플랫폼 수수료는 퍼센트 하나로 끝나지 않습니다. 플랫폼 수수료, 결제(PG) 수수료, 수수료에 붙는 부가세가 겹겹이 쌓이고, 부가세가 어디에 붙는지는 플랫폼마다 다릅니다. 화자는 이 차이를 검산하지 않고 배포했다가 오류 네 건을 잡았습니다. 실효 수수료율을 소수 첫째 자리에서 반올림해 금액과 퍼센트가 서로 맞지 않았던 것이 그중 하나입니다. 의뢰인이 사업자일 때 붙는 3.3% 원천징수 조건이 빠져 실수령액이 높게 나온 것도 있었습니다. 화자는 가격 13개와 여러 조건 조합을 넣고 세 가지 결과를 대조했습니다. 독립 스크립트(Python Decimal), 화면 표를 만드는 생성기, 브라우저에서 실제로 돌아가는 계산입니다. 불일치가 0건이 될 때까지 배포하지 않았습니다.
