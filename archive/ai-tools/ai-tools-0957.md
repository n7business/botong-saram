---
id: ai-tools-0957
domain: ai-tools
claim: 고객이 Claude 커넥터 메뉴에 서버 주소 하나만 넣고 연결하게 하려면 서버에 OAuth 인증 서버를 붙이고 클라이언트 자동 등록(DCR)과
  PKCE(S256)를 넣어야 한다. 계정 설정에는 연결된 AI 앱 목록과 끊기 버튼을 둬야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://www.gpters.org/vibe-coding/post/내-웹-서비스를-claude-커스텀-커넥터로-연결한-방법-시행착오-4가지-mx656blw
  author: chanhyounglee
  seen: '2026-12-03'
  quote: 계정 설정에는 연결된 AI 앱 목록과 끊기 버튼을 뒀습니다.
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
- OAuth
- DCR
- PKCE
- 커스텀커넥터
- Claude
---
Claude는 서버 주소만 받은 뒤 /.well-known/oauth-authorization-server를 읽어 로그인 방법을 스스로 찾습니다. DCR과 PKCE(S256)를 넣으면 고객이 따로 설정하지 않아도 Claude가 스스로 등록하고 로그인 창을 엽니다. 연결 화면에서는 로그인하고, AI가 쓸 워크스페이스를 고르고, 허용을 누르게 합니다. 로그인이나 가입을 하고 돌아와도 연결 요청이 그대로 남아 있어야 합니다. 고객이 직접 연결을 끊을 수 있도록 계정 설정에 연결된 AI 앱 목록과 끊기 버튼을 두세요.
