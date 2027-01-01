---
id: ai-tools-1674
domain: ai-tools
claim: 윈도우에서 npm으로 클로드 코드를 설치하다 'running scripts is disabled on this system' 오류가 나면,
  보안 정책을 풀기 전에 PowerShell용 공식 설치 명령으로 바꿔 설치하면 된다.
status: verified
evidence: policy
confidence: 0.83
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-02'
  quote: The policy applies to script files, so it doesn't affect the PowerShell installer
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
- 윈도우
- 설치오류
- npm
verified_by: 공식 출처
---
이 오류는 윈도우 PowerShell의 실행 정책이 npm이 만든 .ps1 스크립트를 막아서 생깁니다. 공식 설치 명령인 irm https://claude.ai/install.ps1 | iex 는 이 정책의 영향을 받지 않습니다. 그래서 실행 정책을 바꾸지 않고도 설치할 수 있습니다. npm을 꼭 써야 한다면 npm 대신 npm.cmd, claude 대신 claude.cmd로 실행하는 방법도 있습니다. 설치 명령은 공식 문서에 나온 주소와 같은지 확인하고 붙여 넣으세요.
