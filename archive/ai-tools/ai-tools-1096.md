---
id: ai-tools-1096
domain: ai-tools
claim: 맥에서 클로드 코드의 컴퓨터 사용(computer use) 기능은 macOS 14 이상에서만 되며, macOS 15 이상이면 2.1.340부터
  백그라운드로 돌아가 그동안 맥을 계속 쓸 수 있다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-09'
  quote: Changed computer use on macOS 15 or later to work in the background, so you
    can keep using your Mac
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- computer-use
- macOS
- 2.1.340
verified_by: 공식 출처
---
2.1.339부터 컴퓨터 사용 기능은 macOS 14 이상을 요구합니다. 클로드 데스크톱 앱에서 금지한 앱은 이 기능이 조작하지 않습니다. 2.1.340부터는 macOS 15 이상에서 이 기능이 백그라운드로 동작해, 클로드가 앱을 다루는 동안에도 사용자가 맥으로 다른 일을 할 수 있습니다. 예전처럼 화면 앞에서 조작하게 하려면 '/config'의 'How Claude uses the apps you allow' 설정을 바꾸면 됩니다. 사무실 맥이 macOS 13 이하라면 이 기능을 쓰기 전에 macOS부터 업데이트해야 합니다.
