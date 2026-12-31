---
id: ai-tools-1579
domain: ai-tools
claim: 클로드 코드 백그라운드 세션은 워크트리에서 코드를 고치면 묻지 않고 커밋하고 원격 저장소에 푸시까지 할 수 있으므로, 직접 확인한 뒤
  올리려면 CLAUDE.md에 커밋과 푸시는 내가 한다고 적어 두어야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2026-12-31'
  quote: Claude commits without asking, and pushes the branch when the repository
    has a remote.
  source: Claude Code 릴리스 노트 (CHANGELOG)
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
- 백그라운드세션
- 깃
- 푸시
- CLAUDE.md
verified_by: 공식 출처
---
에이전트 뷰나 claude --bg로 맡긴 백그라운드 세션이 자기 워크트리에서 코드를 고치면, 클로드는 일을 마치기 전에 결과를 남기려고 묻지 않고 커밋합니다. 저장소에 원격 주소가 연결돼 있으면 브랜치를 푸시하고, 작업에 따라 초안 풀 리퀘스트도 엽니다. 공개 저장소라면 확인하지 않은 내용이 외부에 보일 수 있습니다. 직접 검토한 뒤 올리고 싶다면 작업 지시나 CLAUDE.md에 '커밋과 푸시는 내가 직접 한다'고 적으세요. 공식 문서는 이런 지시가 있으면 클로드가 깃 작업을 사용자에게 맡긴다고 설명합니다. 이 경우 에이전트 뷰에서 세션을 지우면 커밋하지 않은 수정도 함께 사라지므로, 필요한 내용을 먼저 커밋해야 합니다.
