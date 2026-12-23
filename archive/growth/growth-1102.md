---
id: growth-1102
domain: growth
claim: 여러 곳에서 내려받은 CSV를 합칠 때는 한글 깨짐, 전화번호·계좌번호 앞자리 0 사라짐, 날짜 형식 섞임, 병합 셀의 빈칸을 먼저 점검해야
  한다고 디스콰이엇 이용자 ehottl은 말한다.
status: candidate
evidence: consensus
confidence: 0.65
sources:
- url: https://disquiet.io/posts/MwCk1V
  author: ehottl
  seen: '2026-12-24'
  quote: 전화번호·계좌번호 앞자리 0 소실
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
- CSV
- 데이터정리
- 정산
---
쇼핑몰, 카드사, 예약 앱에서 받은 파일은 저장 방식이 서로 달라 그대로 합치면 값이 망가질 수 있습니다. ehottl은 실무에서 자주 터지는 문제로 네 가지를 꼽습니다. CP949로 저장된 파일을 UTF-8로 읽어 한글이 깨지는 경우, 전화번호나 계좌번호의 앞자리 0이 사라지는 경우, 2025-12-21과 12/21/2025처럼 날짜 형식이 섞이는 경우, 병합된 셀이 빈칸으로 읽히는 경우입니다. 전화번호와 계좌번호 열은 숫자가 아니라 텍스트로 불러오고, 날짜는 한 형식으로 맞춘 뒤 합치세요. 03/04/2025처럼 월과 일이 헷갈리는 값은 자동으로 바꾸지 말고 원본을 확인하세요.
