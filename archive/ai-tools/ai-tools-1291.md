---
id: ai-tools-1291
domain: ai-tools
claim: 클로드 코드 자동 모드가 막은 동작 때문에 일이 멈췄다면, v2.1.347부터는 새로 뜨는 확인창에서 Ctrl+X 뒤 Y를 눌러 항상
  허용하거나 Ctrl+X 뒤 O를 눌러 이번 한 번만 허용할 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-15'
  quote: press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- auto-mode
- permissions
- 2.1.347
verified_by: 공식 출처
---
자동 모드(auto mode)는 위험해 보이는 명령을 막습니다. 그래서 필요한 명령이 막히면 클로드가 그대로 멈출 때가 있습니다. v2.1.347부터는 이럴 때 막힌 동작을 허용할지 묻는 창이 뜹니다. 터미널 명령이라면 Ctrl+X 다음 Y를 누르면 앞으로 항상 허용되고, Ctrl+X 다음 O를 누르면 이번 한 번만 허용됩니다. 무슨 명령인지 확실하지 않으면 '한 번만'을 고르세요. 그래야 위험한 명령이 계속 허용된 채로 남지 않습니다.
