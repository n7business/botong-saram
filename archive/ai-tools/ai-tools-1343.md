---
id: ai-tools-1343
domain: ai-tools
claim: AI 받아쓰기 결과를 사람이 검수할 때는 전체를 처음부터 읽지 말고, AI가 애매하다고 표시한 구간만 모아 보여 주는 검수 화면을 만들어
  그 부분만 판단하게 해야 검수량이 크게 준다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=70fqh_KXjeY
  author: 조코딩 JoCoding
  seen: '2026-12-16'
  quote: 애매하거나 확실하지 않은 부분만 사람이 판단하도록 검수 UI를 만들어 둡니다.
  source: 조코딩 JoCoding
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 받아쓰기
- 자막
- 검수
- 휴먼인더루프
---
AI에게 자막을 만들게 할 때 확실하지 않은 구간을 '의심'으로 표시하게 하고, '의심만 보기'와 전체 보기를 고를 수 있는 검수 화면도 함께 만들어 달라고 요청합니다. 사람은 표시된 구간만 확인해 고치고, 다 고치면 SRT 자막 파일로 내려받습니다. 실제로 이 방식으로 두 글자 오류를 잡아냈습니다. 다만 의심으로 표시된 구간이 대부분 맞을 수도 있으니, 표시된 곳은 원본 소리를 들어 확인해야 합니다.
