---
id: ai-tools-1672
domain: ai-tools
claim: 클로드 구독이 살아 있는데 클로드 코드에 'This organization has been disabled'가 뜨면 다시 결제하지 말고,
  컴퓨터에 남은 예전 API 키가 구독 로그인 대신 쓰이고 있는지부터 확인해야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-02'
  quote: That credential can be an API key that overrides your subscription login.
  source: Claude Code 공식 문서
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-02-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 로그인오류
- API키
- 구독
verified_by: 공식 출처
---
이 오류는 클로드 코드가 보낸 인증 정보가 비활성화된 조직의 것일 때 나옵니다. 구독에 문제가 없어도 예전에 넣어 둔 API 키가 구독 로그인보다 먼저 쓰이면 생길 수 있습니다. 먼저 컴퓨터에 ANTHROPIC_API_KEY 환경변수가 남아 있는지 확인하세요. 예전 회사나 외주 프로젝트에서 받은 키라면 환경변수에서 지우고 클로드 코드를 다시 실행하세요. 키를 지우기 전에 그 키를 쓰는 다른 프로그램이 있는지도 확인해야 합니다.
