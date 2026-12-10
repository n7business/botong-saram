---
id: ai-tools-1178
domain: ai-tools
claim: Node.js 18이나 20에서 npm으로 클로드 코드를 설치했다면 6월에 나온 옛 버전(2.1.197)이 깔렸을 수 있으므로, 'claude
  --version'으로 확인하고 최신 버전으로 다시 설치해야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-11'
  quote: Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from
    June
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
- 설치
- npm
- 업데이트
verified_by: 공식 출처
---
2.1.345 이전에는 Node.js 18·20 환경에서 버전을 지정하지 않고 npm install을 하면 최신판이 아니라 6월에 나온 2.1.197이 설치됐다. 이 경우 그 뒤에 나온 보안 수정과 버그 수정을 받지 못한다. 'claude --version'에 2.1.197처럼 낮은 숫자가 나오면 다시 설치해야 한다. 이제는 버전을 고정하지 않으면 최신판이 설치된다.
