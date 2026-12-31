---
id: ai-tools-1622
domain: ai-tools
claim: 클로드 코드가 커넥터에서 받아 저장한 파일은 작업 폴더가 아니라 ~/.claude/projects 아래 connector-downloads에
  쌓이므로, 고객 자료를 받았다면 이 폴더도 따로 확인하고 정리해야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic (anthropics/claude-code)
  seen: '2027-01-01'
  quote: Added saving files that connectors offer, in `connector-downloads` under
    `~/.claude/projects`
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 커넥터
- 개인정보
- 파일정리
verified_by: 공식 출처
---
v2.1.354부터 클로드 코드는 커넥터가 제공하는 파일을 내 컴퓨터에 저장할 수 있습니다. 저장 위치는 업무 폴더가 아니라 ~/.claude/projects 아래의 connector-downloads입니다. 고객 계약서나 신분증 같은 자료를 받았다면 업무 폴더만 지워서는 사본이 남을 수 있습니다. 일이 끝나면 이 폴더를 열어 필요한 파일은 옮기고 나머지는 지우세요. 터미널, VS Code, 데스크톱 앱에서 되는 기능이며, 팀·엔터프라이즈 요금제는 소유자가 파일 전송(File transfers)을 켜야 쓸 수 있습니다.
