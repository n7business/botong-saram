---
id: ai-tools-0973
domain: ai-tools
claim: AI 작업물을 사람이 고치거나 AI의 수정안을 반려했다면 이유를 메신저에 말로만 남기지 말고, 그 결정과 이유, 올바른 해결 방향을 AI
  메모리·스킬·규칙 파일에 바로 기록하고 기계적으로 막을 수 있는 실수는 차단 규칙(린트)으로 추가해야 같은 문제가 되풀이되지 않는다.
status: verified
evidence: observed
confidence: 0.6
sources:
- url: https://www.youtube.com/watch?v=GIVf8SyXi8I
  author: 레인 | AI 바이브코딩 (@Vibe_RaiN)
  seen: '2026-12-05'
  quote: 80곳 이상 직접 수정 요청을 했지만 40개, 20개로 줄었고 최근에는 8개까지 줄었다
  source: 레인 | AI 바이브코딩 (@Vibe_RaiN)
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-06'
  quote: We didn’t want engineers to have to make the same correction twice
  source: Anthropic Engineering 블로그
- url: https://www.gpters.org/ax-education/post/개발자의-ai-검증verification-방식-기업-교육-비개발-4개-업무-적용-설계-mwyjl4fz
  author: 김태현
  seen: '2026-11-28'
  quote: 고친 이유를 즉시 차단 린트 규칙 한 줄로 추가해요.
  source: 지피터스 GPTers
first_seen: '2026-12-05'
last_confirmed: '2026-12-06'
review_by: '2027-01-04'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 에이전트
- 스킬
- 재귀적개선
- 피드백
verified_by: 실무자 실측(단일 출처)
mentions: 3
---
품질이 덜 좋은 베타라도 빨리 만들어 써 보고, 내 피드백과 다른 사람의 피드백을 받아 계속 고치는 것이 에이전트 품질을 높이는 가장 좋은 방법이다. 무엇이 잘됐고 무엇이 왜 별로였는지, 어떻게 바꿀지를 텍스트·이미지·영상 등 어떤 형식으로든 알려 주면 된다. 화자 사례에서 처음 유튜브 영상 편집을 맡겼을 때는 직접 고쳐 달라고 한 곳이 80곳이 넘었다. 이후 40개, 20개로 줄었고 최근에는 8개까지 줄었다. 에이전트는 단기간에 완성되지 않으므로 꾸준히 손봐야 한다.
