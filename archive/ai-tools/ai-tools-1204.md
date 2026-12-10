---
id: ai-tools-1204
domain: ai-tools
claim: 알아서 일을 끝내는 AI 에이전트에게 멈출 조건을 줄 때는 '안내가 뜨면 멈춰'처럼 넓게 쓰지 말아야 한다. 로그인 요구, 보안 확인,
  오류처럼 실제로 진행을 막는 창을 구체적으로 적고, 늘 떠 있는 안내 문구는 멈출 이유가 아니라고 함께 적어야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/automation/post/브라우저-에이전트에-영업-리서치-넘기는-중-ego-lite와-aside에-단계별로-나눠-맡겼어요-mxhw4eiv
  author: 광밤
  seen: '2026-12-11'
  quote: 입력칸이나 화면에 늘 보이는 안내 문구는 멈출 이유가 아니야.
  source: 지피터스 GPTers
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 브라우저에이전트
- 프롬프트
- 멈춤조건
---
할 일을 문장으로 받아 알아서 처리하는 에이전트는 지시를 글자 그대로 따릅니다. 지시문에 '제한 안내가 뜨면 멈춰'라고 적었더니, 에이전트가 입력칸에 늘 떠 있는 회색 주의 문구를 제한 안내로 읽고 아무것도 하지 않은 채 멈췄습니다. 멈출 조건은 '실제로 진행을 막는 창(로그인 요구, 보안 확인, 오류)이 뜰 때만'처럼 좁혀 적어야 합니다. 화면에 늘 보이는 안내 문구는 무시해도 된다고 따로 알려 주어야 합니다. 상대에게 알림이 가거나 비용이 드는 버튼은 누르지 말라는 금지 조건도 함께 적어 두어야 합니다.
