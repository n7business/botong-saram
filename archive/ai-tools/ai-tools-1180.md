---
id: ai-tools-1180
domain: ai-tools
claim: 윈도우에서 Bash 명령의 백슬래시를 두 번씩 바꿔 주는 PreToolUse 훅을 걸어 두었다면 지워야 한다. 2.1.340부터는 필요
  없고, 그대로 두면 rm이 엉뚱한 파일을 지울 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-11'
  quote: since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- windows
- hooks
- 안전
verified_by: 공식 출처
---
2.1.340부터 윈도우의 Bash 명령은 백슬래시를 Git Bash와 똑같이 처리한다. 그래서 예전에 백슬래시를 두 번 쓰도록 바꿔 주던 훅은 이제 필요 없다. 2.1.341부터는 이런 훅이 백슬래시를 두 번으로 바꾼 명령을 대부분 거부한다. 그대로 두면 삭제 명령이 잘못된 경로를 가리킬 위험이 있다. 설정 파일의 hooks 항목에서 해당 훅을 찾아 지우면 된다.
