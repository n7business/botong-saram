---
id: ai-tools-0953
domain: ai-tools
claim: Claude 커넥터의 MCP 툴 설명에는 그 툴이 하는 일만 적어야 한다. '다음에 어느 툴을 부르라'는 순서나 AI 행동 지시는 넣지
  말고, 잘못된 값이 들어오면 무엇이 틀렸는지 알려 주는 오류를 돌려주게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/vibe-coding/post/내-웹-서비스를-claude-커스텀-커넥터로-연결한-방법-시행착오-4가지-mx656blw
  author: chanhyounglee
  seen: '2026-12-03'
  quote: 툴 설명에는 하는 일만 쓰고, 다른 툴을 부르라는 말이나 AI 행동 지시는 넣지 않는 게 기준이었어요.
  source: 지피터스 GPTers
first_seen: '2026-12-03'
last_confirmed: '2026-12-03'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- MCP
- Claude디렉터리
- 툴설명
- 커스텀커넥터
---
Claude 디렉터리에 커넥터를 올리려면 툴 설명에 하는 일만 써야 하고, 다른 툴을 부르라는 말이나 AI 행동 지시는 넣지 않는 것이 기준입니다. 화자는 처음에 '만든 뒤에는 진행 상황 툴을 부른다' 같은 순서 문장을 넣었습니다. 이 문장들을 빼고 다시 시험해도 툴 5개가 모두 정상으로 작동했습니다. 그 대신 잘못된 값이 들어오면 무엇이 틀렸는지 설명하는 오류 메시지를 돌려주게 하면 됩니다.
