# 윈도우에서 Bash 명령의 백슬래시를 두 번씩 바꿔 주는 PreToolUse 훅을 걸어 두었다면 지워야 한다. 2.1.340부터는 필요 없고, 그대로 두면 rm이 엉뚱한 파일을 지울 수 있다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.340부터 윈도우의 Bash 명령은 백슬래시를 Git Bash와 똑같이 처리한다. 그래서 예전에 백슬래시를 두 번 쓰도록 바꿔 주던 훅은 이제 필요 없다. 2.1.341부터는 이런 훅이 백슬래시를 두 번으로 바꾼 명령을 대부분 거부한다. 그대로 두면 삭제 명령이 잘못된 경로를 가리킬 위험이 있다. 설정 파일의 hooks 항목에서 해당 훅을 찾아 지우면 된다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files
