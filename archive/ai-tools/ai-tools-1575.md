---
id: ai-tools-1575
domain: ai-tools
claim: 클로드 코드를 지울 때 ~/.claude 폴더까지 삭제하면 설정·허용한 도구·MCP 연결 설정·대화 기록이 모두 사라지므로, 다시 쓸
  가능성이 있다면 프로그램만 지우고 이 폴더는 남겨 두어야 한다.
status: verified
evidence: policy
confidence: 0.93
sources:
- url: https://code.claude.com/docs/en/setup
  author: Anthropic
  seen: '2026-12-31'
  quote: Removing configuration files will delete all your settings, allowed tools,
    MCP server configurations, and session history.
  source: Claude Code 공식 문서
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 삭제
- 백업
- 대화기록
verified_by: 공식 출처
---
클로드 코드 프로그램을 지우는 일과 설정 파일을 지우는 일은 별개입니다. 재설치가 목적이라면 설치한 방법에 맞는 삭제 명령으로 프로그램만 지우고, 사용자 폴더의 .claude 폴더와 .claude.json 파일은 그대로 두세요. 완전히 지우려면 필요한 대화 기록과 설정을 먼저 다른 곳에 복사해 둡니다. VS Code 확장, JetBrains 플러그인, 데스크톱 앱도 같은 폴더를 쓰기 때문에 하나라도 남아 있으면 다음에 실행할 때 폴더가 다시 생깁니다. 완전 삭제가 목적이라면 이 프로그램들을 먼저 지운 뒤 폴더를 삭제하세요.
