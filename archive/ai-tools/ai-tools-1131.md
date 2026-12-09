---
id: ai-tools-1131
domain: ai-tools
claim: 클로드 코드가 구글 드라이브 문서나 슬랙 대화, 지라 업무 티켓을 직접 읽고 고치게 하려면 MCP로 해당 서비스를 연결하면 된다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: read your design docs in Google Drive, update tickets in Jira
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-09'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- MCP
- 구글드라이브
- 슬랙
- 연동
verified_by: 공식 출처
---
MCP(Model Context Protocol)는 AI 도구를 외부 자료와 연결하는 공개 표준입니다. 이것으로 연결하면 클로드 코드가 구글 드라이브의 문서를 읽고, 지라 티켓을 수정하고, 슬랙에서 자료를 가져올 수 있습니다. 직접 만든 사내 도구도 연결할 수 있습니다. 처음 연결할 때는 공식 MCP 빠른 시작(quickstart) 안내를 따라 서버 하나부터 끝까지 연결해 보면 됩니다. 연결하면 그 서비스의 자료가 AI로 넘어가므로 필요한 서비스만 고르는 것이 좋습니다.
