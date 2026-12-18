---
id: ai-tools-1171
domain: ai-tools
claim: 클로드 코드를 구독 요금제로 쓰려 한다면 컴퓨터에 ANTHROPIC_API_KEY 환경변수가 설정되어 있는지 먼저 확인하고, 클로드 코드가
  그 키를 쓸지 물을 때 함부로 승인하지 말아야 한다. 승인하면 구독 로그인 단계를 건너뛰고 그 API 키로 실행된다.
status: verified
evidence: policy
confidence: 0.65
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-11'
  quote: If you've set the `ANTHROPIC_API_KEY` environment variable and you approve
    the key when Claude Code asks whether to use it, Claude Code skips the login prompt.
  source: Claude Code 공식 문서
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- API키
- 로그인
- 비용
verified_by: 공식 출처
mentions: 1
---
공식 문서에 따르면 ANTHROPIC_API_KEY 환경변수가 설정되어 있고 클로드 코드가 그 키를 쓸지 물을 때 승인하면 로그인 화면이 나오지 않습니다. 예전에 다른 프로그램 때문에 API 키를 설정해 둔 적이 있다면, 의도와 달리 구독 대신 API 키로 쓰게 될 수 있습니다. API 키 사용분은 구독과 별도인 Console 선불 크레딧에서 빠지므로, 구독을 쓸 생각이라면 승인하지 말고 로그인 안내를 따르세요. 계정을 바꾸려면 세션 안에서 '/login'을 입력하면 됩니다.
