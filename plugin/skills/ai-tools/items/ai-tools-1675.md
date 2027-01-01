# 클로드 코드를 npm으로 설치했다면 sudo를 붙여 설치하거나 npm update -g로 올리지 말고, npm install -g @anthropic-ai/claude-code@latest로 업데이트해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

sudo를 붙여 설치하면 권한 문제와 보안 위험이 생길 수 있고, 클로드 코드가 스스로 업데이트하지도 못합니다. npm update -g는 처음 설치할 때의 버전 범위를 따르기 때문에 최신판으로 올라가지 않을 수 있습니다. 업데이트할 때는 npm install -g @anthropic-ai/claude-code@latest를 실행하세요. 끝나면 claude --version으로 버전을 확인합니다. 권한 오류가 계속 나면 sudo를 붙이지 말고 공식 설치 명령(네이티브 설치)으로 바꾸는 것이 좋습니다.

- 근거 policy · 처음 2027-01-02 · 최근 확인 2027-01-02 · 재검토 2027-02-01 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-02 · https://code.claude.com/docs/en/setup
  > Avoid `npm update -g`, which respects the semver range from the original install
