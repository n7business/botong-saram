---
id: ai-tools-1673
domain: ai-tools
claim: 클로드 코드에 로그인할 때 브라우저가 안 열리거나 로그인 뒤 localhost 연결 오류가 나면, 터미널에서 c를 눌러 로그인 주소를
  복사해 브라우저에서 직접 열고 나온 코드를 붙여 넣으면 된다.
status: verified
evidence: policy
confidence: 0.86
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-02'
  quote: At the interactive login prompt, press `c` to copy the URL, or select it
    in the terminal.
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
- WSL
- 원격접속
verified_by: 공식 출처
---
WSL2나 원격 접속(SSH) 환경에서는 로그인 창이 안 열리거나, 로그인 뒤 localhost 연결 오류가 뜨기도 합니다. 이 오류를 고치지 않아도 로그인은 마칠 수 있습니다. 로그인 화면에서 c를 눌러 주소를 복사하고, 지금 쓰는 컴퓨터의 브라우저에 붙여 넣어 로그인하세요. 브라우저에 나온 코드를 터미널의 'Paste code here' 자리에 붙여 넣으면 됩니다. 붙여넣기가 안 되면 윈도우 터미널에서는 마우스 오른쪽 클릭이나 Shift+Insert를 써 보세요. 그래도 안 되면 claude auth login 명령으로 로그인하면 됩니다.
