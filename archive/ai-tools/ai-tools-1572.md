---
id: ai-tools-1572
domain: ai-tools
claim: 윈도우에서 클로드 코드가 업데이트된 직후 'claude is not recognized'가 뜨면 바로 재설치하지 말고, 설치 폴더에 남은
  claude.exe.old 백업 파일의 이름을 claude.exe로 되돌려 보면 된다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2026-12-31'
  quote: the directory keeps the backup but has no `claude.exe`
  source: Claude Code 공식 문서
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 윈도우
- 업데이트
- 오류해결
verified_by: 공식 출처
---
윈도우에서는 업데이트할 때 기존 claude.exe를 백업 이름으로 바꾼 뒤 새 파일을 넣는데, 이 과정이 실패하면 백업만 남고 claude.exe가 없어질 수 있습니다. 사용자 폴더 아래 .local\bin 폴더를 열어 claude.exe가 없고 'claude.exe.old.숫자' 파일이 있는지 확인하세요. 있다면 숫자가 가장 큰 최신 파일의 이름을 claude.exe로 바꾸고, 터미널에서 claude --version을 실행해 버전 번호가 나오는지 봅니다. 백업 파일이 없거나 이름을 바꿔도 안 되면 PowerShell에서 공식 설치 명령(irm https://claude.ai/install.ps1 | iex)으로 다시 설치합니다. 업데이트와 상관없이 처음 설치할 때부터 이 오류가 났다면 PATH 설정 문제일 가능성이 큽니다.
