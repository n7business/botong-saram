# 윈도우에서 클로드 코드 v2.1.348에 새로 들어간 홈 폴더 삭제(rm) 차단은 Git Bash에 직접 친 명령에만 적용되고 스크립트나 PowerShell 안의 명령은 막지 못하므로, 이 차단만 믿고 삭제 명령을 자동 승인하지 말아야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

v2.1.348부터 윈도우의 Git Bash 명령에 홈 폴더를 지우는 rm이 직접 들어 있으면 클로드 코드가 실행을 거부합니다. 하지만 스크립트 파일, bash -c, PowerShell 안에 든 삭제 명령은 이 검사로 막지 못합니다. 그러니 이 안전장치가 생겼다고 삭제 명령을 자동으로 허용하면 안 됩니다. 지우는 명령은 실행 전에 사람이 직접 확인하세요.

- 근거 policy · 처음 2026-12-16 · 최근 확인 2026-12-16 · 재검토 2027-01-15 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-16 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > refuses an `rm` of your home folder typed directly in a Git Bash command, though not one in a script, `bash -c` or PowerShell
