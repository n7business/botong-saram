# 윈도우에서 클로드 코드를 설치하다 'The process cannot access the file' 오류가 나면, 다른 설치 창을 닫고 백신 검사가 끝나기를 기다린 뒤 다운로드 폴더를 지우고 다시 설치해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

이 오류는 대개 앞서 실행한 설치가 아직 돌고 있거나, 백신 프로그램이 내려받는 중인 파일을 검사하고 있을 때 납니다. 먼저 설치 명령을 실행한 다른 PowerShell 창을 모두 닫고 백신 검사가 끝나기를 기다리세요. 그다음 사용자 폴더 아래 .claude\downloads 폴더만 지우고 설치 명령을 다시 실행합니다. 이때 상위 폴더인 .claude를 통째로 지우면 설정과 대화 기록까지 사라질 수 있으니 downloads 폴더만 지워야 합니다.

- 근거 policy · 처음 2027-01-01 · 최근 확인 2027-01-01 · 재검토 2027-01-31 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-01 · https://code.claude.com/docs/en/troubleshoot-install
  > Close any other PowerShell windows running the installer and wait for antivirus scans to release the file.
