---
id: ai-tools-1610
domain: ai-tools
claim: 윈도우에서 클로드 코드가 실행하는 명령을 샌드박스로 격리하려면 일반 윈도우나 WSL 1이 아니라 WSL 2 안에 설치해야 한다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/setup
  author: Anthropic
  seen: '2027-01-01'
  quote: Linux toolchains or sandboxed command execution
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
- WSL
- 샌드박스
- 보안
verified_by: 공식 출처
---
클로드 코드는 윈도우에 바로 설치할 수도 있고 WSL(윈도우 안에서 돌리는 리눅스) 안에 설치할 수도 있습니다. 공식 문서의 비교표를 보면 명령을 격리해 실행하는 샌드박스 기능은 WSL 2에서만 지원되고, 일반 윈도우와 WSL 1에서는 지원되지 않습니다. 격리가 필요하면 WSL 2를 켠 다음, PowerShell이 아니라 WSL 터미널 안에서 리눅스용 설치 명령을 실행하세요. 실행할 때도 WSL 터미널에서 claude를 입력합니다. 윈도우 프로그램과 윈도우 폴더 위주로 일하고 격리가 필요 없다면 일반 윈도우 설치로 충분합니다.
