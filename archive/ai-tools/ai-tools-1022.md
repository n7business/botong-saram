---
id: ai-tools-1022
domain: ai-tools
claim: '클로드 데스크톱·클라우드·리모트 컨트롤 세션에서 오래 걸리는 스킬은 ''백그라운드에서 실행(Run in background)''으로
  돌려 두고 대화를 계속하면 되고, 대화 안에서 끝까지 보여야 하는 스킬은 스킬 frontmatter에 ''background: false''를
  적어 두면 된다.'
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-06'
  quote: Added "Run in background" for a running skill in Desktop, cloud and Remote
    Control sessions
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 스킬
- 백그라운드
- 데스크톱
verified_by: 공식 출처
---
2.1.337부터 실행 중인 스킬을 백그라운드로 넘길 수 있다. 영상 편집이나 자료 수집처럼 오래 걸리는 스킬을 돌리는 동안에도 다른 일을 시킬 수 있다는 뜻이다. 이 기능은 데스크톱 앱, 클라우드, 리모트 컨트롤 세션에서 쓸 수 있다. Bedrock·Vertex 같은 외부 제공자를 거쳐 쓰는 경우는 빠진다. 중간에 사람이 확인해야 하는 스킬이라면 frontmatter에 background: false를 넣어 대화 안에 붙잡아 둬야 한다.
