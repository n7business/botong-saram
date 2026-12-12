---
id: ai-tools-1227
domain: ai-tools
claim: 클로드 코드에 수정을 맡길 때는 '버그 고쳐'처럼 뭉뚱그리지 말고 어떤 상황에서 어떤 증상이 나는지 구체적으로 적어야 하며, 큰 일은
  단계로 나눠 시켜야 한다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-12'
  quote: Break complex tasks into steps
  source: Claude Code 공식 문서
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 프롬프트
- 사용법
verified_by: 공식 출처
---
공식 입문 안내는 '버그 고쳐' 대신 '틀린 비밀번호를 넣으면 빈 화면이 뜨는 로그인 버그를 고쳐'처럼 증상을 구체적으로 적으라고 권합니다. 데이터 표 만들기, 조회·수정 기능, 화면 만들기처럼 여러 단계가 걸린 일은 번호를 붙여 단계별로 시키는 편이 낫다고 합니다. 고치기 전에 먼저 해당 부분을 분석하게 해서 구조를 파악시키는 것도 권합니다.
