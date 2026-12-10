---
id: ai-tools-1207
domain: ai-tools
claim: AI 자동 작업이 결과 보고와 '보고가 없다'는 경고를 같은 메신저 연결로 보내고 있다면 경고는 다른 경로로 옮겨야 한다. 메시지 발송도
  명령이 끝났을 때가 아니라 슬랙이 돌려준 메시지 번호를 받았을 때 성공으로 쳐야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/automation/post/메일마다-사람이-보지-않아도-될까-영업-리드-에이전트에-발송을-넘기기까지-mxhbiz1s
  author: 아그나르
  seen: '2026-12-10'
  quote: 그런데 감시도 같은 길로 DM을 보내고 있었어요. 보고와 경고가 함께 끊겼어요.
  source: 지피터스 GPTers
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 자동화
- 모니터링
- 슬랙
- 알림
---
영업 메일 에이전트의 회차 보고와 감시 경고가 같은 슬랙 연결을 쓰고 있었습니다. 그 연결이 꺼지자 보고와 경고가 함께 끊겼고, 회차 3번이 아무 알림 없이 지나갔습니다. 작업 자체는 멀쩡히 돌았지만 사람은 로그를 열어 보기 전까지 알 수 없었습니다. 감시 경고는 보고와 다른 경로로 보내도록 나눠야 합니다. 발송 명령이 끝났다고 보낸 것으로 치지 말고, 슬랙이 돌려준 메시지 번호를 받았을 때만 보낸 것으로 처리해야 합니다.
