---
id: ai-tools-0875
domain: ai-tools
claim: AI 코딩 도구로 만든 앱을 AWS에 올릴 때 AI가 단순한 IAM 액세스 키 방식을 제안하더라도 그대로 따르지 말고, AWS SSO와
  MFA를 직접 설정해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.youtube.com/watch?v=9I-ZNPbqYJo
  author: 한범 (서울대 교수, @ProfHanBuhm)
  seen: '2026-11-29'
  quote: 키, 요금, 환불, 업데이트마다 이런 구멍이 숨어 있어요.
  source: 서울대 한범 교수의 AI 바이브코딩 (@ProfHanBuhm)
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- aws
- 보안
- mfa
- 클로드코드
- 앱판매
---
클로드 코드 같은 AI 코딩 도구는 AWS 설정을 쉽게 끝내려고 IAM 액세스 키를 쓰자고 할 수 있습니다. 이 키가 내 컴퓨터에 저장돼 있으면 노트북을 도난당하기만 해도 다른 사람이 비싼 서비스를 쓰고 요금은 내 계정으로 청구될 수 있습니다. AWS SSO 로그인과 MFA(2단계 인증)로 바꾸면 이 위험을 줄일 수 있습니다. SSO·MFA 설정, PG사 가입, 웹훅 키 연동은 AI가 대신 결정하지 않고 사람에게 넘기는 일이니, 이 단계는 사람이 직접 할 시간을 잡아 두세요. 단계마다 왜 그렇게 고르는지 이해하고 진행해야 합니다.
