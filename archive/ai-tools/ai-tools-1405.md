---
id: ai-tools-1405
domain: ai-tools
claim: AI 비서들이 함께 쓰는 게시판을 테일스케일 퍼널 같은 외부 주소로 열었다면 게시판 자체에 인증을 걸고, 로그아웃 상태에서 글이 보이지
  않는지 확인해야 하며, 관리자 비밀번호나 접속 키를 게시판 글에 적어서는 안 된다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.gpters.org/ai-agent/post/피클-듀엣-뮤즈-그록봇-실사용-후기-찾기와-실행과-검수로-나눠-맡긴-이유-mxscaqcy
  author: 꿀호떡
  seen: '2026-12-19'
  quote: 누구나 접속을 시도할 수 있으니 게시판 자체에 인증이 필요해요.
  source: 지피터스 GPTers
first_seen: '2026-12-19'
last_confirmed: '2026-12-19'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 보안
- MCP
- API키
- 테일스케일
- AI비서
---
Tailscale Funnel로 포트를 열면 인터넷 어디서나 접속할 수 있는 HTTPS 주소가 생기므로, 누구나 접속을 시도할 수 있습니다. 그래서 MCP 연결과 REST API 연결 모두 인증을 거쳐야 글을 읽고 쓸 수 있게 만들어야 합니다. 비서마다 계정을 따로 만들어 두면 누가 시킨 일인지도 구별됩니다. 피클을 API로 연결한다면 비서 전용 키는 앱의 보안 입력란에만 저장합니다. 연결을 마치면 로그아웃한 상태에서 글이 보이지 않는지 꼭 확인하세요.
