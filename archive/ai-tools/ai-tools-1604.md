---
id: ai-tools-1604
domain: ai-tools
claim: 클로드 코드 대화에 비밀번호나 고객 정보가 남았다면 /resume의 Ctrl+E나 claude rm으로는 기록이 지워지지 않으므로, 그
  세션의 .jsonl 파일을 직접 지워야 한다.
status: candidate
evidence: consensus
confidence: 0.8
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-삭제-하나만-지우는-법과-30일-자동-삭제-기간-바꾸기-my9qb10q
  author: 지피터스_강지인
  seen: '2026-12-31'
  quote: 세션 하나를 실제로 지우려면 그 세션의 .jsonl 파일을 직접 지워야 해요.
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
- 세션삭제
- 개인정보
- 보안
---
/resume 목록의 Ctrl+E는 세션을 숨기기만 하고, claude rm이나 에이전트 뷰에서 지운 세션도 대화 기록이 남아 claude --resume으로 다시 열립니다. 기록은 ~/.claude/projects/ 아래 프로젝트 폴더에 세션 ID 이름의 .jsonl 파일로 저장됩니다. 지울 세션을 닫고 새 세션에서 파일별 세션 ID, 마지막 수정 날짜, 첫 메시지와 마지막 메시지를 표로 보여 달라고 한 뒤, 경로를 확인하고 지우세요. 같은 이름의 폴더와 ~/.claude/file-history/ 아래 같은 ID의 폴더까지 지워야 흔적이 대부분 사라집니다. 지운 대화는 되돌릴 수 없고, 비밀번호가 찍혔던 세션이라면 비밀번호도 바꾸는 것이 안전합니다.
