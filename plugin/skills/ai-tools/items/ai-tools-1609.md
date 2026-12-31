# 맥에서 클로드 코드 로그인 정보가 암호화되지 않은 파일로 저장되는 것을 막으려면, claude doctor에 'macOS Keychain is not writable' 경고가 있는지 확인하고 키체인을 고친 뒤 다시 로그인해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

맥에서 클로드 코드는 로그인 정보를 암호화된 키체인에 저장합니다. 그런데 키체인이 잠겨 있거나 키체인 암호가 맥 계정 암호와 어긋나면 ~/.claude/.credentials.json이라는 일반 텍스트 파일에 대신 저장합니다. 터미널에서 claude doctor를 실행해 'macOS Keychain is not writable'로 시작하는 경고가 있는지 보세요. 경고가 있으면 안내된 해결 방법을 먼저 따르고, 보통은 security unlock-keychain ~/Library/Keychains/login.keychain-db 명령으로 잠금을 풉니다. 경고가 사라지면 /logout을 한 뒤 claude를 다시 실행해 로그인해야 정보가 키체인으로 옮겨집니다. 로그아웃하면 저장된 MCP 서버 로그인과 플러그인 비밀값도 지워지므로 다시 연결할 준비를 하고 진행하세요.

- 근거 policy · 처음 2027-01-01 · 최근 확인 2027-01-01 · 재검토 2027-01-31 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-01 · https://code.claude.com/docs/en/troubleshoot-install
  > Claude Code saves your login to the plaintext `~/.claude/.credentials.json` file instead.
