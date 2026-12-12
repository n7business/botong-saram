# JetBrains IDE에서 클로드 코드를 쓰려면 마켓플레이스 플러그인만 깔아서는 안 되고, 클로드 코드 CLI를 따로 설치한 뒤 IDE를 다시 시작해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

IntelliJ, PyCharm, WebStorm 같은 JetBrains IDE용 클로드 코드는 JetBrains 마켓플레이스에서 플러그인으로 설치합니다. 이 플러그인은 클로드 코드 CLI가 있어야 동작하고, CLI는 따로 설치해야 합니다. 플러그인만 깔고 안 된다고 헤매지 말고 터미널에서 CLI부터 설치하세요. 그다음 IDE를 다시 시작하면 됩니다.

- 근거 policy · 처음 2026-12-12 · 최근 확인 2026-12-12 · 재검토 2027-01-11 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-12 · https://code.claude.com/docs/en/overview
  > The plugin requires the Claude Code CLI, installed separately
