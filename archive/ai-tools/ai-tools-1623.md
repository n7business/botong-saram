---
id: ai-tools-1623
domain: ai-tools
claim: 클로드 코드에서 여러 줄로 된 지시를 쓸 때 Enter를 누르면 바로 전송되므로, 줄을 바꾸려면 Ctrl+J를 눌러야 쓰다 만 지시가
  나가는 일을 막을 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/keybindings
  author: Anthropic
  seen: '2027-01-01'
  quote: Insert a newline without submitting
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
- 단축키
- 줄바꿈
- 입문
verified_by: 공식 출처
---
클로드 코드 터미널 입력창에서 Enter는 줄바꿈이 아니라 전송입니다. 조건을 여러 줄로 적다가 Enter를 누르면 앞부분만 전달되어 클로드가 엉뚱하게 일을 시작할 수 있습니다. 줄을 바꿀 때는 Ctrl+J를 누르세요. 지시가 길면 Ctrl+G를 눌러 외부 편집기에서 쓰는 방법도 있습니다. 단축키가 손에 맞지 않으면 /keybindings로 설정 파일을 열어 바꿀 수 있고, 저장하면 재시작 없이 바로 적용됩니다.
