---
id: growth-0844
domain: growth
claim: AI 코딩 도구로 만든 앱을 공개하거나 결제를 붙이기 전에는 Supabase 표마다 RLS(누가 어떤 줄을 볼지 정하는 규칙)가 켜져
  있는지 확인해야 하며, 대시보드에서 만든 표는 기본으로 켜지지만 SQL 편집기나 다른 도구로 만든 표는 직접 켜야 한다고 결제 서비스 개발사 메이크세렌디는
  말한다.
status: candidate
evidence: consensus
confidence: 0.7
sources:
- url: https://disquiet.io/products/1f368819-b241-409d-8ddf-514ed07b7f30
  author: 메이크세렌디
  seen: '2026-12-10'
  quote: SQL 편집기나 다른 도구로 만든 표는 직접 켜야 해요.
  source: 디스콰이엇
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
- Supabase
- 보안
- 결제
- 출시점검
---
Lovable·Bolt·Cursor 같은 도구로 앱을 만들면 데이터베이스로 Supabase를 쓰는 경우가 많습니다. Supabase 대시보드에서 만든 표는 RLS가 기본으로 켜지지만, SQL 편집기나 다른 도구로 만든 표는 사장이 직접 켜야 합니다. RLS가 꺼져 있으면 손님 정보나 주문 내역이 다른 사람에게 보일 수 있습니다. 결제를 붙이기 직전에 표 목록을 하나씩 열어 RLS가 켜져 있는지 보고, 직접 확인하기 어렵다면 개발자에게 표마다 RLS가 켜져 있는지 물어보세요.
