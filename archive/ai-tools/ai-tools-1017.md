---
id: ai-tools-1017
domain: ai-tools
claim: JetBrains IDE(IntelliJ·PyCharm 등)에서 클로드 코드를 쓰려면 플러그인만 설치해서는 안 되고 클로드 코드 CLI를
  따로 설치해야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-06'
  quote: The plugin requires the Claude Code CLI, installed separately
  source: Claude Code 공식 문서
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- JetBrains
- 설치
verified_by: 공식 출처
---
JetBrains 마켓플레이스의 클로드 코드 플러그인은 클로드 코드 CLI가 있어야 작동합니다. 플러그인을 설치하기 전이나 후에 터미널에서 CLI 설치 명령을 실행하고 IDE를 다시 시작해야 합니다. 반면 데스크톱 앱에는 클로드 코드가 들어 있어 CLI를 따로 설치하지 않아도 됩니다. 어느 화면에서 쓸지에 따라 설치 절차가 다르다는 점을 미리 알아 두면 됩니다.
