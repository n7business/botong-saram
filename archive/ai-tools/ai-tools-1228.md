---
id: ai-tools-1228
domain: ai-tools
claim: 클로드 코드가 묻지 않고 처리할 수 있는 동작의 범위는 권한 모드로 정해지므로, 작업 성격에 맞게 Shift+Tab으로 권한 모드를 바꿔
  가며 써야 한다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-12'
  quote: Press `Shift+Tab` to cycle permission modes
  source: Claude Code 공식 문서
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 권한모드
- 안전
verified_by: 공식 출처
---
클로드 코드 세션의 권한 모드는 클로드가 사용자에게 묻지 않고 실행할 수 있는 동작의 범위를 정합니다. 세션 중 언제든 Shift+Tab을 누르면 권한 모드가 차례로 바뀝니다. 중요한 파일이나 실제 업무 시스템을 다룰 때는 변경 전에 묻는 모드로 두세요. 그러면 클로드가 수정안을 보여 줄 때 직접 승인할 수 있습니다.
