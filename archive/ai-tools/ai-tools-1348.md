---
id: ai-tools-1348
domain: ai-tools
claim: AI 판정 기준을 고칠 때는 평가 사례를 연습용과 확인용(숨겨 둔 시험용)으로 나누고, 연습용 점수만 오르고 확인용 점수가 그대로면 그
  수정은 채택하지 말고 되돌려야 한다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.gpters.org/ai-agent/post/infinitary-사용기-llm-평가-개선을-에이전트에게-두-가지-스킬로-맡겨보기-mxog5mnn
  author: 아그나르
  seen: '2026-12-16'
  quote: train만 좋아지면 되돌린다는 hillclimb 규칙대로 이것도 되돌렸어요.
  source: 지피터스 GPTers
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 평가셋
- 과적합
- train-test
- hillclimb
verified_by: 실무자 실측(단일 출처)
---
고칠 때 본 사례에만 맞춘 수정은 새 사례에서는 효과가 없는 과적합일 수 있습니다. 평가 사례를 연습용(train)과 확인용(test)으로 나누고, 확인용은 수정하는 동안 들여다보지 않습니다. 사례에서는 수정안이 연습용 점수를 1~2명 올렸지만 확인용 점수는 기준선과 같았고, 규칙대로 되돌렸습니다. 다만 되돌린 수정 안에 진짜 버그 수정이 섞여 있다면 그 부분만 따로 떼어 반영할 수 있습니다.
