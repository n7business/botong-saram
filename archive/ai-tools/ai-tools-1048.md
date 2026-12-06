---
id: ai-tools-1048
domain: ai-tools
claim: AI가 웹페이지나 대시보드 화면을 '고쳤습니다'라고 해도 수정 요청을 바로 닫지 말아야 한다. 요청할 때 찍어 둔 원래 화면과 같은 창
  크기에서 수정된 화면을 나란히 비교하고, 사람이 확인한 뒤에만 완료 처리해야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://www.gpters.org/vibe-coding/post/ai에게-오른쪽-위-버튼-여백-좀-줄여줘-설명하다-지쳐서-만든-오픈소스-툴-html-review-bridge-mxbpq7d0
  author: 사용자
  seen: '2026-12-07'
  quote: AI한테 보냈다고 코멘트를 바로 닫아버리면 안 된다
  source: 지피터스 GPTers
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- UI 수정
- 검증
- 클로드 코드
---
AI 코딩 도구로 만든 화면은 AI가 고쳤다고 답해도 애매하게 고쳐졌거나, 창 폭이 달라 문제가 다시 보이는 경우가 많다. 수정을 요청할 때 해당 부분의 캡처와 당시 창 크기를 함께 남겨 두어야 한다. 그다음 '요청 → 확인 대기 → 완료' 세 단계로 관리하고, 원본 캡처와 수정 화면을 비교한 뒤 사람이 직접 닫아야 한다. 임시 캡처 파일도 사람이 최종 확인을 마친 뒤에 정리해야 무엇이 고쳐졌는지 헷갈리지 않는다.
