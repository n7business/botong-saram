---
id: ai-tools-1615
domain: ai-tools
claim: 윈도우에서 클로드 코드를 설치하다 'The process cannot access the file' 오류가 나면, 다른 설치 창을 닫고
  백신 검사가 끝나기를 기다린 뒤 다운로드 폴더를 지우고 다시 설치해야 한다.
status: verified
evidence: policy
confidence: 0.86
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: Close any other PowerShell windows running the installer and wait for antivirus
    scans to release the file.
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
- 설치
- 오류해결
verified_by: 공식 출처
---
이 오류는 대개 앞서 실행한 설치가 아직 돌고 있거나, 백신 프로그램이 내려받는 중인 파일을 검사하고 있을 때 납니다. 먼저 설치 명령을 실행한 다른 PowerShell 창을 모두 닫고 백신 검사가 끝나기를 기다리세요. 그다음 사용자 폴더 아래 .claude\downloads 폴더만 지우고 설치 명령을 다시 실행합니다. 이때 상위 폴더인 .claude를 통째로 지우면 설정과 대화 기록까지 사라질 수 있으니 downloads 폴더만 지워야 합니다.
