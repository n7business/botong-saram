---
id: ai-tools-0874
domain: ai-tools
claim: 느린 시스템의 일부만 고쳐 기존 시스템에 붙이는 방식은 오히려 복잡도만 늘릴 수 있으므로, 얻는 성능 개선이 늘어나는 복잡도를 감당할
  만한지 먼저 따져야 한다.
status: verified
evidence: observed
confidence: 0.5
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-11-29'
  quote: In our case, the gains didn’t justify the added complexity.
  source: Anthropic Engineering 블로그
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: '2026-12-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 시스템이전
- 재작성
- 의사결정
verified_by: 실무자 실측(단일 출처)
---
보통은 느린 부분만 다시 만드는 방식이 안전하다고 권합니다. 하지만 Anthropic이 출력 처리 부분만 Rust로 바꿨더니 CPU 사용량은 8~10%만 줄었습니다. 대신 토큰 하나가 두 언어 사이를 세 번 오가면서 새로운 부담이 생겼습니다. 결국 이들은 전체를 다시 만들었고 요청당 CPU를 약 70% 줄였습니다. AI 덕분에 전체를 다시 만드는 비용이 많이 낮아졌다는 점도 함께 따져 볼 만합니다. 다만 전체를 다시 만든다면 검증 수단부터 갖춰야 합니다.
