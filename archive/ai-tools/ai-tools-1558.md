---
id: ai-tools-1558
domain: ai-tools
claim: 클로드 코드의 실행 허락 창이 번거롭더라도 처음부터 통째로 끄지 말고, 되돌리기 어려운 명령을 훅으로 막은 뒤 오토 모드로 시작해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/ai-agent/post/매니저-ai가-자꾸-물어볼-때-사람의-인지-부담은-어떻게-줄일까-my8bd1pw
  author: 아그나르
  seen: '2026-12-30'
  quote: 허락 창부터 끄는 것은 권하지 않아요.
  source: 지피터스 GPTers
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 오토모드
- 훅
- 안전
---
클로드 코드가 명령마다 허락을 구해 번거롭더라도 허락 창부터 끄지 마세요. 먼저 큰 폴더 통째로 지우기나 원본 코드 강제 덮어쓰기처럼 되돌리기 어려운 명령을 훅(정해진 순간마다 자동으로 도는 검사 코드)으로 막습니다. 그다음 다른 AI가 명령을 먼저 심사하는 오토 모드를 켜고, /auto-mode-setup을 입력하면 내 작업 환경에 맞는 설정 초안을 받을 수 있습니다. 초안은 읽어 보고 저장하세요. 훅은 목록에 적힌 명령만 막으므로, 목록에 없는 위험한 명령은 그대로 실행될 수 있습니다.
