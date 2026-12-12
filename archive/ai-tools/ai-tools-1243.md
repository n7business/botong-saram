---
id: ai-tools-1243
domain: ai-tools
claim: 고객이나 직원의 답변을 AI로 정리할 때 이름·숫자 같은 민감 정보는 AI 지시문으로 가려 달라고 부탁하지 말고, AI에 보내기 전에
  프로그램에서 먼저 가려야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.gpters.org/ax-education/post/임원-사전-인터뷰를-음성-대화형으로-바꾼-순서-stt-고른-이야기까지-mxi81ghv
  author: 꿀호떡(한가경)
  seen: '2026-12-12'
  quote: 지시문은 모델이 놓칠 수 있지만, 코드에서 가린 값은 Claude로 넘어가지 않습니다.
  source: 지피터스 GPTers
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 개인정보
- 마스킹
- 음성인식
- 설문
---
지시문에 '개인정보는 가려라'라고 적어도 모델이 놓칠 수 있습니다. 반면 서버 코드에서 먼저 가린 값은 AI로 아예 넘어가지 않습니다. 녹음 파일은 저장하지 않고 글만 남기면 보관해야 할 자료도 줄어듭니다. 다만 휴대폰이나 크롬의 기본 음성 인식은 말을 글로 바꾸는 과정에서 원래 음성이 이미 구글 같은 외부 서버를 거쳤을 수 있습니다. 보안 설명 자료에는 이 점도 함께 적어 두어야 합니다.
