---
id: ai-tools-1484
domain: ai-tools
claim: AI에게 문서의 표에서 숫자를 뽑게 할 때는 쪽수·표 번호·행 이름과 함께 열 이름 위의 큰 제목까지 알려 주고, 답을 받은 뒤 그 칸을
  원문에서 직접 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.gpters.org/news/post/클로드-논문-요약-프롬프트-4개-표와-본문의-숫자가-다를-때-대조하는-법-my2abakl
  author: 지피터스_강지인
  seen: '2026-12-26'
  quote: 클로드에 열 이름과 그 위에 적힌 큰 제목 까지 한 쌍으로 알려 줍니다.
  source: 지피터스 GPTers
first_seen: '2026-12-26'
last_confirmed: '2026-12-26'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 프롬프트
- 표읽기
- PDF
- 숫자검증
---
표 하나에 같은 열 이름이 두 번 나오면 AI에게 열 이름만 알려 줘서는 어느 칸인지 구별되지 않습니다. '8쪽 표 2, 큰 모델 행, BLEU 아래 EN-FR'처럼 큰 제목과 열 이름을 한 쌍으로 적으세요. 빈칸은 채우지 말고 그대로 두라고도 지시하세요. 답을 받으면 열 제목뿐 아니라 왼쪽 끝의 행 이름까지 따라가 확인하세요. 한 줄만 어긋나도 전혀 다른 숫자가 됩니다.
