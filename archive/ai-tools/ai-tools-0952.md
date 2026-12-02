---
id: ai-tools-0952
domain: ai-tools
claim: 내 웹서비스를 Claude 커스텀 커넥터로 연결할 때는 커넥터용 권한과 사용 한도를 새로 만들지 말아야 한다. MCP 툴마다 웹에서 쓰던
  기능을 그대로 불러 쓰게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/vibe-coding/post/내-웹-서비스를-claude-커스텀-커넥터로-연결한-방법-시행착오-4가지-mx656blw
  author: chanhyounglee
  seen: '2026-12-03'
  quote: 툴마다 웹에서 쓰던 기능을 그대로 부르게 해서 권한과 사용 한도를 커넥터용으로 따로 만들지 않았어요.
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
- 커스텀커넥터
- Claude
- 권한
- 바이브코딩
---
커넥터(MCP 서버)에는 목록 보기, 만들기, 진행 상황 보기처럼 꼭 필요한 툴만 몇 개 둡니다. 툴마다 웹 화면에서 쓰던 기능을 그대로 부르게 하면 웹과 같은 권한·사용 한도 규칙이 커넥터에도 똑같이 걸립니다. 커넥터용 규칙을 따로 만들면 웹과 어긋나 권한이 새거나 한도를 우회하는 구멍이 생길 수 있습니다. 화자 사례에서는 툴을 5개만 두고 모두 기존 웹 기능을 부르게 했습니다.
