---
id: ai-tools-1364
domain: ai-tools
claim: 클로드 코드 대화가 날아가는 것을 막으려면 세션이 끝날 때마다 대화 기록을 요약해 저장하는 SessionEnd 훅을 설정해 두어야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://yozm.wishket.com/magazine/detail/4088/
  author: 디논
  seen: '2026-12-17'
  quote: 세션이 끝날 때마다 대화 기록을 요약해 저장해 두는 기능이다.
  source: 요즘IT
first_seen: '2026-12-17'
last_confirmed: '2026-12-17'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- hooks
- SessionEnd
- 기록보존
---
터미널에서 클로드 코드를 쓰다 보면 대화 내용이 사라질 수 있습니다. SessionEnd 훅을 걸어 두면 세션이 끝날 때마다 대화 기록이 자동으로 요약돼 저장됩니다. 명령어를 몰라도 클로드에게 'SessionEnd 훅으로 세션 종료 시 대화 요약을 저장해 달라'고 하면 설정해 줍니다. 설정한 뒤에는 세션을 한 번 끝내 보고 요약 파일이 실제로 생겼는지 확인하세요.
