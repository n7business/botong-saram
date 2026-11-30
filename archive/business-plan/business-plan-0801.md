---
id: business-plan-0801
domain: business-plan
claim: AI가 후보 문서를 모은 뒤 그 안을 직접 찾아 읽는 방식은 한 문항에 평균 146초가 걸렸습니다. 그러니 현장에서 몇 초 안에 답해야
  하는 질문에는 기존처럼 검색기가 조각을 건네는 방식을 쓰고, 새 방식은 여러 문서를 견줘야 하는 질문에만 써야 합니다.
status: candidate
evidence: observed
confidence: 0.6
sources:
- url: https://eopla.net/magazines/49669
  author: 방동걸(웨이스)
  seen: '2026-11-30'
  quote: DR-DCI는 830문항에서 문항당 평균 146초가 걸렸습니다.
  source: 이오플래닛 매거진
first_seen: '2026-11-30'
last_confirmed: '2026-11-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI도입
- 문서검색
- 응답속도
- RAG
---
DR-DCI 논문의 830문항 시험(GPT-5.4 nano)에서 후보를 모아 직접 읽는 방식은 정답률이 62.9%에서 71.2%로 올랐습니다. 대신 한 문항에 평균 146초가 걸렸습니다. 설비 매뉴얼, 품질 이력, 거래 문서처럼 여러 문서를 견줘야 답이 나오는 질문에는 이 방식이 맞습니다. 반대로 즉시 답이 필요한 현장 질문에는 지금의 RAG 방식이 여전히 맞습니다. 모든 질문을 한 방식으로 처리하려 하지 말고, 질문 유형별로 방식을 나눠 정해야 합니다.
