---
id: ai-tools-1669
domain: ai-tools
claim: 한글 문서를 AI에게 읽혀 답하게 할 때는 본문만 확인하지 말고, 표 안의 내용까지 제대로 읽었는지 따로 시험해야 한다.
status: candidate
evidence: anecdote
confidence: 0.5
sources:
- url: https://www.youtube.com/watch?v=A0tIt5f5K34
  author: 테디노트 TeddyNote (해커톤 1위 참가자 발언 요약)
  seen: '2027-01-01'
  quote: 한글 문서에는 표 안에 중요한 정보가 많다는 점에 주목했습니다.
  source: 테디노트 TeddyNote
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 한글문서
- 표
- RAG
- 검증
---
한글 문서에는 금액, 날짜, 조건 같은 중요한 정보가 표 안에 들어 있는 경우가 많습니다. AutoRAG 해커톤에서 1위를 한 참가자도 이 점에 주목해 한글 문서를 잘 다루게 하는 기능을 목표로 삼았습니다. 문서를 AI에 올린 뒤에는 표에만 있는 값을 몇 개 물어보고 원본과 맞춰 보세요. 행과 열이 섞이거나 값이 빠졌다면 표를 엑셀 등으로 따로 옮겨 주는 방법을 시도해 볼 수 있습니다. 원문에는 표를 얼마나 자주 잘못 읽는지에 대한 수치가 없으므로, 쓰는 도구와 문서로 직접 확인해야 합니다.
