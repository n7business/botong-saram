---
id: ai-tools-1020
domain: ai-tools
claim: '''claude -p''로 예약 실행하는 클로드 코드 자동화는 2.1.337부터 자동 모드가 동작을 검사하지 못하면 오류(exit 1)로
  끝나므로, 스크립트에서 종료 코드를 확인해 실패 알림을 받게 해야 한다.'
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-06'
  quote: 'Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1
    when auto mode could not check an action'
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
- 자동화
- auto-mode
- 예약작업
- 오류처리
verified_by: 공식 출처
---
밤사이 정기 수집이나 보고서 작성처럼 'claude -p'나 SDK로 클로드 코드를 사람 없이 돌리는 경우가 해당된다. 2.1.337부터는 자동(auto) 모드의 안전 검사가 어떤 동작을 확인하지 못하면 실행이 is_error: true, 종료 코드 1로 끝난다. 결과를 확인하지 않는 스크립트는 작업이 멈춘 것도 모른 채 넘어갈 수 있다. 종료 코드가 0이 아니면 알림을 보내게 해 두어야 한다. 예전처럼 오류로 끝나지 않게 하려면 CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1을 설정하면 되지만, 그만큼 검사받지 않은 동작이 조용히 지나갈 수 있다.
