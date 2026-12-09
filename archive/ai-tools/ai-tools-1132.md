---
id: ai-tools-1132
domain: ai-tools
claim: 팀에서 같은 절차로 반복하는 작업이 있다면 클로드 코드의 스킬로 묶어 두면 된다. 그러면 '/review-pr'처럼 이름만 불러 누구나
  같은 방식으로 실행할 수 있다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: package repeatable workflows your team can share
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-09'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 스킬
- 팀공유
- 업무표준화
verified_by: 공식 출처
---
스킬은 반복하는 작업 절차를 하나로 묶어 팀원과 나눠 쓰는 기능입니다. 공식 문서에는 '/review-pr'이나 '/deploy-staging' 같은 예가 나옵니다. 사람마다 다르게 하던 절차를 스킬로 만들면 누가 실행해도 같은 단계와 같은 기준으로 처리됩니다. 처음에는 가장 자주 하는 일 하나만 스킬로 만들어 써 보고 하나씩 늘리는 것이 좋습니다.
