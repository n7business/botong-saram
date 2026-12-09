# '수정 자동 수락(accept edits)' 모드로 예약 실행하는 클로드 코드 자동화에 파일 이동(mv)이 들어 있다면, 2.1.340부터는 설정에 'Bash(mv *)' 같은 허용 규칙을 넣어 두어야 작업이 멈추지 않는다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

클로드 코드 2.1.340부터 수정 자동 수락(accept edits) 모드는 mv 명령을 쓸 때마다 사용자에게 묻습니다. 사람이 지켜보지 않는 헤드리스·백그라운드·예약 실행에는 답할 사람이 없습니다. 그래서 허용 규칙이 없으면 파일 이동 단계에서 작업이 진행되지 않습니다. 파일을 옮기거나 이름을 바꾸는 정기 자동화를 이 모드로 돌리고 있다면 업데이트 전에 settings.json의 허용 규칙에 'Bash(mv *)'를 넣어 두세요. 업데이트한 다음 날에는 결과 폴더를 직접 열어 파일이 제대로 옮겨졌는지 확인해야 합니다.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- anthropics · 2026-12-09 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`
