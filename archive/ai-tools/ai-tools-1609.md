---
id: ai-tools-1609
domain: ai-tools
claim: 맥에서 클로드 코드 로그인 정보가 암호화되지 않은 파일로 저장되는 것을 막으려면, claude doctor에 'macOS Keychain
  is not writable' 경고가 있는지 확인하고 키체인을 고친 뒤 다시 로그인해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: Claude Code saves your login to the plaintext `~/.claude/.credentials.json`
    file instead.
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
- 맥
- 보안
- 로그인
verified_by: 공식 출처
---
맥에서 클로드 코드는 로그인 정보를 암호화된 키체인에 저장합니다. 그런데 키체인이 잠겨 있거나 키체인 암호가 맥 계정 암호와 어긋나면 ~/.claude/.credentials.json이라는 일반 텍스트 파일에 대신 저장합니다. 터미널에서 claude doctor를 실행해 'macOS Keychain is not writable'로 시작하는 경고가 있는지 보세요. 경고가 있으면 안내된 해결 방법을 먼저 따르고, 보통은 security unlock-keychain ~/Library/Keychains/login.keychain-db 명령으로 잠금을 풉니다. 경고가 사라지면 /logout을 한 뒤 claude를 다시 실행해 로그인해야 정보가 키체인으로 옮겨집니다. 로그아웃하면 저장된 MCP 서버 로그인과 플러그인 비밀값도 지워지므로 다시 연결할 준비를 하고 진행하세요.
