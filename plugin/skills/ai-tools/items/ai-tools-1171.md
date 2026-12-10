# 클로드 코드를 구독 요금제로 쓰려 한다면 컴퓨터에 ANTHROPIC_API_KEY 환경변수가 설정되어 있는지 먼저 확인하고, 클로드 코드가 그 키를 쓸지 물을 때 함부로 승인하지 말아야 한다. 승인하면 구독 로그인 단계를 건너뛰고 그 API 키로 실행된다.

🏛 공식 발표 · Claude Code 공식 문서

공식 문서에 따르면 ANTHROPIC_API_KEY 환경변수가 설정되어 있고 클로드 코드가 그 키를 쓸지 물을 때 승인하면 로그인 화면이 나오지 않습니다. 예전에 다른 프로그램 때문에 API 키를 설정해 둔 적이 있다면, 의도와 달리 구독 대신 API 키로 쓰게 될 수 있습니다. API 키 사용분은 구독과 별도인 Console 선불 크레딧에서 빠지므로, 구독을 쓸 생각이라면 승인하지 말고 로그인 안내를 따르세요. 계정을 바꾸려면 세션 안에서 '/login'을 입력하면 됩니다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://code.claude.com/docs/en/quickstart
  > If you've set the `ANTHROPIC_API_KEY` environment variable and you approve the key when Claude Code asks whether to use it, Claude Code skips the login prompt.
