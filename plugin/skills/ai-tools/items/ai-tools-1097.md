# 윈도우에서 클로드 코드를 쓴다면 2.1.340부터 Bash 명령의 백슬래시가 Git Bash와 똑같이 처리되므로, 스킬이나 지시문에 백슬래시를 두 번 연달아 쓴(\\) 명령이 있는지 점검해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.340부터 윈도우에서 클로드 코드가 실행하는 Bash 명령은 백슬래시를 Git Bash와 같은 방식으로 처리합니다. 그래서 예전 동작에 맞춰 경로에 백슬래시를 두 번 연달아 적어 둔 스킬이나 CLAUDE.md 명령은 결과가 달라질 수 있습니다. 업데이트한 뒤에는 이런 명령이 든 스킬을 한 번씩 돌려 보고 결과가 그대로인지 확인하세요.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- anthropics · 2026-12-09 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Windows: Changed how Bash commands treat backslashes, to match Git Bash
