---
id: ai-tools-1606
domain: ai-tools
claim: 터미널에서 쓴 클로드 코드 대화는 기본 설정에서 30일이 지나면 알림 없이 지워지므로, 오래 남기거나 더 빨리 지우려면 settings.json의
  cleanupPeriodDays 값을 바꿔야 한다.
status: candidate
evidence: consensus
confidence: 0.8
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-삭제-하나만-지우는-법과-30일-자동-삭제-기간-바꾸기-my9qb10q
  author: 지피터스_강지인
  seen: '2026-12-31'
  quote: 이 정리는 알림 없이 진행돼서
  source: 지피터스 GPTers
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- cleanupPeriodDays
- 대화기록
- 설정
---
클로드 코드는 세션을 시작할 때마다 오래된 기록을 뒤에서 정리하며, 기본 보관 기간은 30일입니다. ~/.claude/settings.json에 "cleanupPeriodDays": 7처럼 남길 날짜 수를 적으면 기간이 바뀝니다. 최솟값은 1이고 0을 넣으면 설정 오류가 납니다. 기간을 줄이면 지난 기록이 지워지므로, 남길 대화가 섞여 있지 않은지 먼저 확인하세요. 나중에 다시 볼 결정이나 결과는 대화에만 두지 말고 별도 파일로 저장해 두는 편이 안전합니다.
