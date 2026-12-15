---
id: ai-tools-1331
domain: ai-tools
claim: 옛것과 새것의 차이 중 가장 앞에서 생기는 오류를 고치면 그 뒤에 가려져 있던 오류가 새로 드러날 수 있으므로, 큰 오류 하나를 고쳤다고
  비교를 멈추지 말아야 한다.
status: verified
evidence: observed
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-16'
  quote: Once it was fixed, they appeared as B and C.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마이그레이션
- 디버깅
- 검증
- 반복비교
verified_by: 실무자 실측(단일 출처)
---
비교할 때는 처음으로 달라지는 지점만 눈에 띄기 때문에, 앞쪽 오류가 뒤쪽 오류를 가리는 일이 생깁니다. 앤트로픽 사례에서는 프롬프트 앞부분의 차이(A)를 고치자 그동안 가려져 있던 다른 차이(B, C)가 새로 나타났습니다. AI에게 옛 프로그램을 옮기게 했다면 오류 하나를 고칠 때마다 같은 비교를 다시 돌리고, 차이가 남지 않을 때까지 되풀이해야 합니다.
