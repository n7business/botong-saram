---
id: ai-tools-1538
domain: ai-tools
claim: 클로드 코드의 /loop나 알림 예약으로 발송·게시 같은 일을 돌린다면, 같은 세션을 두 창에 열었을 때 두 번 실행되던 문제가 고쳐진
  v2.1.354 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-30'
  quote: Fixed reminders and `/loop` running twice when a session is open in two windows
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- loop
- 예약작업
- 중복실행
- 업데이트
verified_by: 공식 출처
---
이전 버전에서는 같은 세션을 창 두 개에 열어 두면 알림 예약과 /loop 반복 작업이 양쪽에서 한 번씩, 모두 두 번 실행됐습니다. v2.1.354부터는 마지막으로 입력한 창에서 한 번만 실행됩니다. 메일 발송이나 글 게시처럼 두 번 하면 곤란한 일을 맡겼다면 claude --version으로 버전부터 확인하세요. 업데이트 전에는 같은 세션을 한 창에서만 열어 두고, 이미 돌린 작업은 보낸편지함이나 게시 목록에서 중복이 없는지 살펴보세요.
