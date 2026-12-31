# 클로드 코드에 지메일·구글 캘린더·마이크로소프트 365를 연결할 때 'doesn't support local OAuth' 오류가 나면 claude mcp add로 넣은 항목을 지우고 claude.ai의 커넥터 페이지에서 연결해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

지메일, 구글 캘린더, 마이크로소프트 365처럼 Anthropic이 직접 운영하는 일부 커넥터는 클로드 코드 안에서 바로 로그인할 수 없습니다. claude mcp add로 주소를 넣고 로그인을 반복해도 해결되지 않습니다. 먼저 claude mcp remove 뒤에 등록한 이름을 붙여 실행해 그 항목을 지우세요. 그다음 claude.ai/customize/connectors에서 서비스를 연결하면 클로드 코드에도 자동으로 나타납니다. 클로드 코드에 API 키가 아니라 claude.ai 구독 계정으로 로그인돼 있어야 합니다.

- 근거 policy · 처음 2027-01-01 · 최근 확인 2027-01-01 · 재검토 2027-01-31 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-01 · https://code.claude.com/docs/en/mcp
  > don't support local OAuth from Claude Code
