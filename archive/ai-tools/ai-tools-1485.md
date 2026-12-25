---
id: ai-tools-1485
domain: ai-tools
claim: AI로 문서의 표와 본문 숫자가 서로 맞는지 대조할 때는 숫자로 검색하게 하지 말고, 숫자를 뺀 채 항목이나 조건 이름으로 본문 문장을
  찾게 해야 다르게 적힌 값을 발견할 수 있다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.gpters.org/news/post/클로드-논문-요약-프롬프트-4개-표와-본문의-숫자가-다를-때-대조하는-법-my2abakl
  author: 지피터스_강지인
  seen: '2026-12-26'
  quote: ‘41.8’로 PDF를 검색하면 ‘41.0’이 적힌 문장은 찾을 수 없어요.
  source: 지피터스 GPTers
first_seen: '2026-12-26'
last_confirmed: '2026-12-26'
review_by: '2027-01-25'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 프롬프트
- 숫자검증
- 문서대조
- PDF
verified_by: 실무자 실측(단일 출처)
---
표에서 본 숫자로 본문을 검색하면 다르게 적힌 문장은 찾을 수 없습니다. 실제로 한 유명 AI 논문은 같은 번역 점수를 표에는 41.8, 본문에는 41.0으로 적었습니다. AI에게는 숫자를 빼고 '큰 모델로 영어를 프랑스어로 번역한 실험'처럼 무엇에 대한 값인지만 알려 주세요. 찾은 원문 문장에 절 번호와 쪽수를 붙이게 한 뒤 표와 비교하게 하세요. 본문에서 찾지 못한 값은 비워 두라고 지시하세요.
