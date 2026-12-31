# 클로드 코드에서 'Login expired'가 자꾸 뜨면 로그인 파일을 다른 컴퓨터로 복사해 쓰고 있지 않은지, 사용량 표시 도구 같은 다른 프로그램이 내 로그인을 함께 쓰고 있지 않은지 확인해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

저장된 로그인 파일(.credentials.json)을 다른 컴퓨터로 복사했다면 컴퓨터마다 /login으로 따로 로그인하고, 다시는 복사하지 마세요. 사용량을 보여 주는 도구처럼 클로드 코드의 로그인을 가져다 쓸 수 있는 프로그램이 있다면 먼저 끄고 /login을 실행합니다. 그 뒤로 로그아웃이 멈추면 그 프로그램이 다시 켜지지 않게 해 두세요. 컴퓨터 시계가 맞지 않아도 로그인이 자주 풀릴 수 있으니 날짜와 시간도 함께 확인합니다.

- 근거 policy · 처음 2026-12-31 · 최근 확인 2026-12-31 · 재검토 2027-01-30 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-31 · https://code.claude.com/docs/en/troubleshoot-install
  > If you keep seeing `Login expired`, check what else uses your saved login
