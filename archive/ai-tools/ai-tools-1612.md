---
id: ai-tools-1612
domain: ai-tools
claim: 윈도우 터미널에서 claude를 입력했는데 클로드 데스크톱 앱이 열리면, 클로드 코드를 다시 설치하지 말고 데스크톱 앱부터 최신 버전으로
  업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: Running `claude` opens the Desktop app instead of the CLI.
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
- 윈도우
- 데스크톱앱
- 오류해결
verified_by: 공식 출처
---
예전 버전의 클로드 데스크톱 앱을 설치한 윈도우 PC에서는 앱의 Claude.exe가 클로드 코드보다 먼저 실행되도록 등록되어 있을 수 있습니다. 그러면 터미널에 claude를 입력해도 클로드 코드 대신 데스크톱 앱이 열립니다. 공식 문서가 안내하는 해결책은 데스크톱 앱을 최신 버전으로 업데이트하는 것입니다. 업데이트한 뒤 새 터미널 창을 열고 claude --version을 입력해 버전 번호가 나오는지 확인하세요.
