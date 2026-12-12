---
id: ai-tools-1225
domain: ai-tools
claim: 윈도우에서 클로드 코드 설치 명령이 실패할 때 'The token && is not a valid statement separator'가
  뜨면 PowerShell 창이고, 'irm is not recognized'가 뜨면 CMD 창이므로 지금 쓰는 창에 맞는 설치 명령으로 바꿔 넣어야
  한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-12'
  quote: you're in PowerShell, not CMD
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
- 설치
- 윈도우
- 오류
verified_by: 공식 출처
---
윈도우용 클로드 코드 설치 명령은 PowerShell용과 CMD용이 다릅니다. 줄 앞에 'PS C:\'가 보이면 PowerShell이고 'C:\'만 보이면 CMD입니다. '&&' 관련 오류는 CMD용 명령을 PowerShell에 넣었을 때 납니다. 'irm' 관련 오류는 PowerShell용 명령을 CMD에 넣었을 때 납니다. 설치 뒤 'claude'를 찾을 수 없다고 나오면 설치 폴더가 PATH에 등록되지 않은 것이니 공식 문서의 'Fix your PATH' 안내를 따르세요.
