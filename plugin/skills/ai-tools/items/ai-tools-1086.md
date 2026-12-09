# 윈도우에서 클로드 코드 설치 명령이 실패하면 PowerShell인지 CMD인지부터 확인하고 그 창에 맞는 명령을 다시 넣어야 한다. '&&' 오류가 나면 PowerShell, 'irm'을 알 수 없다고 나오면 CMD에 있는 것이다.

🏛 공식 발표 · Claude Code 공식 문서

윈도우의 클로드 코드 설치 명령은 PowerShell용과 CMD용이 따로 있습니다. 명령 줄 앞에 'PS C:\'가 보이면 PowerShell이고, 'PS' 없이 'C:\'만 보이면 CMD입니다. 'The token '&&' is not a valid statement separator'가 뜨면 CMD용 명령을 PowerShell에 넣은 것이니 PowerShell용 명령(irm ... | iex)을 쓰면 됩니다. 반대로 ''irm' is not recognized'가 뜨면 CMD에 있는 것이니 CMD용 명령을 쓰면 됩니다. 그 밖의 오류(403 등)는 공식 설치 문제 해결 페이지에서 오류 문구로 찾아보면 됩니다.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-09 · https://code.claude.com/docs/en/quickstart
  > If you see `The token '&&' is not a valid statement separator`, you're in PowerShell, not CMD.
