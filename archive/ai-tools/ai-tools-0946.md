---
id: ai-tools-0946
domain: ai-tools
claim: PC에 인증서가 여러 장 있다면, 자동화는 인증서 이름과 회사명이 맞을 때만 암호를 넣게 해야 한다. 못 찾으면 목록 맨 위 인증서를
  고르는 식으로 넘어가지 말고, 그 자리에서 멈춘 뒤 사람에게 알려야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://yozm.wishket.com/magazine/detail/4056/
  author: 새벽세시
  seen: '2026-12-03'
  quote: 인증서 이름과 회사명이 맞을 때만 암호를 넣고, 못 찾으면 그 자리에서 멈춘 뒤 저에게 알립니다.
  source: 요즘IT
first_seen: '2026-12-03'
last_confirmed: '2026-12-03'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 공동인증서
- 대상확인
- 실패시중단
---
화자의 스크립트는 이름으로 인증서를 찾다가 못 찾으면 목록 맨 위 줄을 골랐다. 그날 회사 인증서가 다른 저장 위치에 있어서 맨 위의 개인 인증서가 골라졌고, 거기에 회사 인증서 암호가 들어갔다. 그 바람에 개인 인증서의 남은 시도 횟수가 하나 줄었다. 화면에는 남은 횟수만 나오고 어느 인증서인지는 나오지 않아서 알아채기도 어렵다. 그래서 대신 고르는 경로를 지우고, 확인이 안 되면 멈추게 했다.
