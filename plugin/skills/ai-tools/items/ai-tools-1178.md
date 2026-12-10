# Node.js 18이나 20에서 npm으로 클로드 코드를 설치했다면 6월에 나온 옛 버전(2.1.197)이 깔렸을 수 있으므로, 'claude --version'으로 확인하고 최신 버전으로 다시 설치해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.345 이전에는 Node.js 18·20 환경에서 버전을 지정하지 않고 npm install을 하면 최신판이 아니라 6월에 나온 2.1.197이 설치됐다. 이 경우 그 뒤에 나온 보안 수정과 버그 수정을 받지 못한다. 'claude --version'에 2.1.197처럼 낮은 숫자가 나오면 다시 설치해야 한다. 이제는 버전을 고정하지 않으면 최신판이 설치된다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June
