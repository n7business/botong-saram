---
id: ai-tools-1670
domain: ai-tools
claim: 클로드 코드에서 로그아웃하면 연결해 둔 MCP 서버 로그인과 플러그인 비밀값까지 함께 지워지므로, 계정만 바꾸려면 로그아웃하지 말고 /login이나
  VS Code의 Switch account를 써야 한다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-02'
  quote: When you log out, Claude Code removes credentials such as your login, saved
    MCP server logins, and plugin secrets
  source: Claude Code 공식 문서
- url: https://code.claude.com/docs/en/vs-code
  author: Anthropic
  seen: '2027-01-02'
  quote: You also lose saved MCP server logins and plugin secrets.
  source: Claude Code 공식 문서
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-02-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 로그아웃
- MCP
- 계정전환
verified_by: 공식 출처
---
클로드 코드에서 /logout을 하거나 VS Code 확장에서 Sign out을 누르면 로그인 정보만 지워지는 것이 아닙니다. 저장된 MCP 서버 로그인과 플러그인에 넣어 둔 비밀값도 함께 삭제됩니다. 계정을 바꾸거나 다시 로그인하려는 것이라면 터미널에서는 실행 중인 세션에 /login을 입력하세요. VS Code에서는 입력창에 /를 치고 Switch account를 고르면 됩니다. 로그인 오류 때문에 로그아웃해야 한다면 연결해 둔 서비스와 플러그인 키를 먼저 적어 두세요. 다시 로그인한 뒤 MCP 서버를 재승인하고 플러그인 비밀값을 다시 넣어야 합니다.
