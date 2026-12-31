---
id: ai-tools-1578
domain: ai-tools
claim: 깃으로 관리하지 않는 일반 업무 폴더에서는 클로드 코드 백그라운드 세션 여러 개에 같은 파일을 동시에 고치게 하면 안 된다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2026-12-31'
  quote: avoid dispatching parallel sessions that edit the same files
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
- 에이전트뷰
- 파일충돌
verified_by: 공식 출처
---
클로드 코드의 백그라운드 세션은 깃 저장소 안에서는 보통 세션마다 별도 작업 폴더(워크트리)로 옮겨 가 파일을 고칩니다. 깃 저장소가 아닌 폴더에서는 이 분리가 되지 않아 모든 세션이 원래 폴더에 바로 씁니다. 견적서나 고객 목록처럼 같은 파일을 두 세션에 맡기면 서로의 수정이 부딪힐 수 있습니다. 동시에 돌리려면 세션마다 다룰 파일을 겹치지 않게 나눠 주세요. 같은 파일을 고쳐야 한다면 한 세션이 끝난 뒤 다음 세션을 시작하는 것이 안전합니다. 깃 저장소라도 이미 열어 둔 대화를 도중에 백그라운드로 보낸 경우에는 원래 작업하던 자리에서 계속 고칩니다.
