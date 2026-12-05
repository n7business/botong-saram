---
id: ai-tools-0781
domain: ai-tools
claim: API로 붙인 챗봇은 claude.ai에서 써 본 느낌대로 동작하리라 기대하지 말고, 하지 말아야 할 답을 시스템 프롬프트에 직접 적은
  뒤 실제 손님에게 내보낼 때와 같은 지시문·도구 연결·채널 설정으로 시험해야 한다. 같은 모델이라도 도구 사용 여부와 기본 지시문 여부에 따라
  곤란한 요청을 들어주는 정도가 달라지기 때문이다.
status: verified
evidence: consensus
confidence: 0.75
sources:
- url: https://www.anthropic.com/research/building-strong-safety-evaluations
  author: Anthropic Engineering
  seen: '2026-11-25'
  quote: match the eval setup to the deployment you want to test.
  source: Anthropic Engineering 블로그
first_seen: '2026-11-25'
last_confirmed: '2026-11-25'
review_by: '2026-12-20'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 챗봇
- 평가
- 배포환경
- 다국어
verified_by: 실무자 실측(단일 출처)
mentions: 1
---
API에서 맨 모델로만 시험하고 통과했다고 안심하면 안 됩니다. 실제 손님이 쓰는 홈페이지 채팅창, 카카오톡 채널, 연결된 예약·조회 도구 같은 설정을 그대로 갖춰서 시험해야 합니다. 외국인 손님을 받는다면 손님이 쓰는 언어로도 따로 시험합니다. Anthropic은 단발 질문 시험을 7개 언어와 여러 제품 화면에서 돌리고 있습니다.
