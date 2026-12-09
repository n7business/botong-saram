---
id: ai-tools-1140
domain: ai-tools
claim: 'AI가 만든 프로그램에서 합계가 지나치게 큰 숫자(예: 13이어야 할 값이 133)로 나온다면, 입력값이 숫자가 아니라 글자로 들어와
  더해지지 않고 이어 붙여진 것인지부터 확인해야 한다.'
status: candidate
evidence: consensus
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=KGFieLeRa_8
  author: 양실장 (양실장의 바이브코딩대학)
  seen: '2026-12-10'
  quote: '''10'' + 5는 105, 10 + 5는 15다.'
  source: 양실장의 바이브코딩대학 (@VibecodingUniversity)
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 검증
- 형변환
- 자바스크립트
---
자바스크립트에서는 덧셈에 글자(문자열)가 하나라도 섞이면 더하지 않고 뒤에 이어 붙인다. 그래서 '10' + 5는 15가 아니라 105가 된다. 화면 입력칸에서 받은 수량이나 금액은 글자로 들어오는 경우가 많아, 합계가 엉뚱하게 커질 수 있다. 이런 결과가 보이면 AI에게 해당 값을 Number()로 숫자로 바꾼 뒤 계산하도록 고치게 하면 된다.
