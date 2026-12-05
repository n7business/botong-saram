---
id: ai-tools-0625
domain: ai-tools
claim: API로 클로드 같은 AI를 붙여 자체 챗봇을 만들었다면 claude.ai에서 써 본 느낌대로 동작할 거라고 기대하지 말고, 하지 말아야
  할 답을 시스템 프롬프트에 직접 적은 뒤 그 설정 그대로 다시 시험해야 한다.
status: merged
evidence: observed
confidence: 0.75
sources:
- url: https://www.anthropic.com/research/building-strong-safety-evaluations
  author: Anthropic
  seen: '2026-11-20'
  quote: was as high as 34 percentage points.
  source: Anthropic Engineering 블로그
first_seen: '2026-11-20'
last_confirmed: '2026-11-20'
review_by: '2026-12-20'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 챗봇
- 시스템프롬프트
- API
- 테스트
verified_by: 실무자 실측(단일 출처)
merged_into: ai-tools-0781
---
같은 모델이라도 시스템 프롬프트가 붙는 claude.ai와 모델을 그대로 부르는 API는 다르게 답합니다. 앤트로픽 시험에서 Claude Fable 5.1은 두 환경 사이 적절 응답률 차이가 최대 34%p였고, 문제 행동을 막는 문장을 시스템 프롬프트에 넣었더니 API 60%에서 claude.ai 94%로 올랐습니다. 내 챗봇에서도 '없는 할인이나 환불을 약속하지 않는다'처럼 금지할 행동을 시스템 프롬프트에 분명히 적으세요. 시험은 실제 고객에게 열 구성 그대로(시스템 프롬프트, 연결 도구까지) 해야 하고, 프롬프트나 모델을 바꿀 때마다 다시 돌려야 합니다.
