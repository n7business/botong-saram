# 윈도우 터미널에서 claude를 입력했는데 클로드 데스크톱 앱이 열리면, 클로드 코드를 다시 설치하지 말고 데스크톱 앱부터 최신 버전으로 업데이트해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

예전 버전의 클로드 데스크톱 앱을 설치한 윈도우 PC에서는 앱의 Claude.exe가 클로드 코드보다 먼저 실행되도록 등록되어 있을 수 있습니다. 그러면 터미널에 claude를 입력해도 클로드 코드 대신 데스크톱 앱이 열립니다. 공식 문서가 안내하는 해결책은 데스크톱 앱을 최신 버전으로 업데이트하는 것입니다. 업데이트한 뒤 새 터미널 창을 열고 claude --version을 입력해 버전 번호가 나오는지 확인하세요.

- 근거 policy · 처음 2027-01-01 · 최근 확인 2027-01-01 · 재검토 2027-01-31 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-01 · https://code.claude.com/docs/en/troubleshoot-install
  > Running `claude` opens the Desktop app instead of the CLI.
