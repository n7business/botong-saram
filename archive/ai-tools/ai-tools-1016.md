---
id: ai-tools-1016
domain: ai-tools
claim: 클로드 코드에 로그인할 때는 클로드 구독(Pro·Max 등) 계정을 쓰는 것이 권장 방식이다. 컴퓨터에 ANTHROPIC_API_KEY가
  설정되어 있다면, 사용할지 묻는 질문에 무심코 승인하지 말고 구독과 API 중 어느 쪽으로 쓸지 먼저 정해야 한다.
status: merged
evidence: policy
confidence: 0.7
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-06'
  quote: If you've set the ANTHROPIC_API_KEY environment variable and you approve
    the key when Claude Code asks whether to use it, Claude Code skips the login prompt.
  source: Claude Code 공식 문서
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 로그인
- API키
- 요금
verified_by: 공식 출처
merged_into: ai-tools-1171
---
클로드 코드는 클로드 구독 계정, 선불 크레딧으로 쓰는 Claude Console(API) 계정, 클라우드 사업자 계정으로 로그인할 수 있고, 공식 문서는 이 가운데 구독 계정을 권장합니다. 환경변수에 ANTHROPIC_API_KEY가 있으면 클로드 코드가 그 키를 쓸지 묻고, 승인하면 로그인 화면을 건너뜁니다. 이때는 구독이 아니라 Console 계정의 선불 크레딧으로 쓰게 되니 의도한 방식인지 먼저 확인해야 합니다. 나중에 계정을 바꾸거나 다시 로그인하려면 실행 중인 세션에서 /login을 입력하면 됩니다.
