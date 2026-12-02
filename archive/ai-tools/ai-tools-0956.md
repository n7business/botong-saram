---
id: ai-tools-0956
domain: ai-tools
claim: Mistral Le Chat에서는 커넥터가 연결돼 있어도 첫 부탁에 '커넥터가 없다'고 답할 수 있다. 같은 부탁을 한 번 더 하면 된다.
  내 서비스 안내 페이지에도 첫 부탁이 실패하면 한 번 더 부탁하라는 문장을 넣어 두는 것이 좋다.
status: candidate
evidence: anecdote
confidence: 0.5
sources:
- url: https://www.gpters.org/vibe-coding/post/내-웹-서비스를-claude-커스텀-커넥터로-연결한-방법-시행착오-4가지-mx656blw
  author: chanhyounglee
  seen: '2026-12-03'
  quote: 같은 부탁을 한 번 더 하니 툴 목록을 묻고 바로 결과를 가져왔어요.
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
- Mistral
- LeChat
- 커넥터
- MCP
- 고객안내
---
화자 사례에서는 연결이 정상인데도 첫 부탁에 커넥터가 없다는 답이 나왔습니다. 서버 기록을 보니 그 대화에서는 툴 목록을 아예 요청하지 않았습니다. 같은 부탁을 한 번 더 하자 툴 목록을 받아 바로 결과를 가져왔습니다. 서버 문제로 단정하기 전에 서버 기록에 툴 목록 요청이 왔는지 먼저 확인하세요. 고객용 안내에는 '한 번 더 부탁해 보세요'라는 문장을 넣어 두면 됩니다.
