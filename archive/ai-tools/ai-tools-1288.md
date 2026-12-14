---
id: ai-tools-1288
domain: ai-tools
claim: AI 에이전트에게 수정을 맡길 때 시도할 때마다 사람 검토와 배포를 거쳐야 결과를 알 수 있게 하지 말고, 사본 안에서 옛것과 새것의
  결과를 몇 초 안에 비교해 주는 검사를 마련해 줘야 한다.
status: verified
evidence: observed
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-15'
  quote: comparing the versions took under a second.
  source: Anthropic Engineering 블로그
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 에이전트
- 샌드박스
- 피드백속도
- 검증
verified_by: 실무자 실측(단일 출처)
---
앤트로픽은 처음에 에이전트가 추측한 원인마다 수정 요청을 올렸습니다. 검토와 배포를 마친 뒤에야 효과를 확인했기 때문에 결과를 받기까지 몇 시간에서 며칠이 걸렸습니다. 이후 사본 환경에 두 버전을 함께 넣었습니다. 같은 입력을 넣었을 때 어디가 다른지 1초 안에 보여 주는 검사를 붙이자, 에이전트가 틀린 추측을 몇 초 만에 버리고 다시 시도할 수 있게 됐습니다. 사람은 사본을 통과한 수정안만 검토하면 됩니다.
