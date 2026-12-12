# 윈도우에서 클로드 코드 설치 명령이 실패할 때 'The token && is not a valid statement separator'가 뜨면 PowerShell 창이고, 'irm is not recognized'가 뜨면 CMD 창이므로 지금 쓰는 창에 맞는 설치 명령으로 바꿔 넣어야 한다.

🏛 공식 발표 · Claude Code 공식 문서

윈도우용 클로드 코드 설치 명령은 PowerShell용과 CMD용이 다릅니다. 줄 앞에 'PS C:\'가 보이면 PowerShell이고 'C:\'만 보이면 CMD입니다. '&&' 관련 오류는 CMD용 명령을 PowerShell에 넣었을 때 납니다. 'irm' 관련 오류는 PowerShell용 명령을 CMD에 넣었을 때 납니다. 설치 뒤 'claude'를 찾을 수 없다고 나오면 설치 폴더가 PATH에 등록되지 않은 것이니 공식 문서의 'Fix your PATH' 안내를 따르세요.

- 근거 policy · 처음 2026-12-12 · 최근 확인 2026-12-12 · 재검토 2027-01-11 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-12 · https://code.claude.com/docs/en/quickstart
  > you're in PowerShell, not CMD
