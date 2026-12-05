# 윈도우에서 클로드 코드 설치 명령이 오류를 내면, 지금 연 창이 PowerShell인지 CMD인지 먼저 확인하고 그 창에 맞는 명령을 다시 넣어야 한다.

🏛 공식 발표 · Claude Code 공식 문서

윈도우 설치 명령은 PowerShell용과 CMD용이 따로 있습니다. 프롬프트 앞에 'PS C:\'가 보이면 PowerShell이고, 'PS' 없이 'C:\'만 보이면 CMD입니다. ''&&' is not a valid statement separator' 오류가 나오면 PowerShell 창에 CMD용 명령을 넣은 것입니다. ''irm' is not recognized' 오류가 나오면 반대로 CMD 창에 PowerShell용 명령을 넣은 것입니다.

- 근거 policy · 처음 2026-12-05 · 최근 확인 2026-12-05 · 재검토 2027-01-04 · 검증 공식 출처

## 출처
- Anthropic (Claude Code Docs) · 2026-12-05 · https://code.claude.com/docs/en/quickstart
  > you're in PowerShell, not CMD.
