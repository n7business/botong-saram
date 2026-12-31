---
id: ai-tools-1611
domain: ai-tools
claim: 클로드 코드를 stable 채널로 쓰는데 새로 나온 모델을 바로 써야 한다면, 자동 업데이트 채널을 latest로 바꿔야 한다.
status: verified
evidence: policy
confidence: 0.87
sources:
- url: https://code.claude.com/docs/en/setup
  author: Anthropic
  seen: '2027-01-01'
  quote: A newly launched model can require a Claude Code version newer than the stable
    channel serves.
  source: Claude Code 공식 문서
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 업데이트
- 모델
verified_by: 공식 출처
---
stable 채널은 보통 일주일쯤 지난 버전을 받는 대신 큰 문제가 생긴 버전을 건너뜁니다. 그래서 막 출시된 모델이 stable보다 더 새로운 클로드 코드 버전을 요구하면 stable에서는 아직 쓰지 못할 수 있습니다. 공식 설치 명령으로 깔았다면 /config의 Auto-update channel을 latest로 바꾼 뒤 claude update를 실행하세요. Homebrew는 이 설정이 아니라 설치한 이름으로 채널이 정해지므로 claude-code@latest를 써야 합니다. 새 모델이 급하지 않다면 stable에 그대로 두고 기다려도 됩니다.
