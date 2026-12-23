---
id: growth-1101
domain: growth
claim: 주문·정산·고객 명단 파일을 합쳐 중복을 지울 때 연락처와 날짜만 기준으로 삼으면 재결제나 부분취소 행까지 지워질 수 있으므로, 금액이나
  메모가 다른 행은 지우기 전에 나란히 비교해야 한다고 medo.dev와 떠비공방은 말한다.
status: candidate
evidence: observed
confidence: 0.65
sources:
- url: https://disquiet.io/posts/MwCk1V
  author: medo.dev
  seen: '2026-12-24'
  quote: 금액이나 메모가 다르면 삭제 전에 두 행을 같이 보여 주는 방식입니다.
  source: 디스콰이엇
first_seen: '2026-12-24'
last_confirmed: '2026-12-24'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 엑셀
- 정산
- 고객명단
- 중복제거
---
같은 손님이 같은 날 두 번 결제하면 연락처와 날짜가 같아서 중복 행처럼 보입니다. medo.dev가 샘플 8행으로 시험해 보니 연락처와 가입일만 기준으로 하면 5행이 남았고, 메모까지 기준에 넣으면 재결제 1건이 살아나 6행이 남았습니다. 중복을 지우기 전에 금액과 메모 열까지 비교하고, 값이 하나라도 다르면 일단 둘 다 남겨 두세요. 전화번호 하이픈과 날짜 표기는 먼저 한 가지로 맞춰야 진짜 중복을 찾을 수 있습니다. 원본 파일은 따로 보관하고, 지운 뒤에는 행 수와 합계 금액을 원본과 맞춰 보세요.
