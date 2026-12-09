# 클로드 코드로 반복 예약 작업을 돌리는데 재시작하거나 세션을 이어 간 뒤 실행이 한 번씩 빠졌다면 2.1.339 이상으로 업데이트해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.339 전에는 반복 예약 작업이 세션을 이어 가거나(resume) 재시작한 뒤 한 회차를 건너뛰는 문제가 있었습니다. 11분·55분 간격처럼 특정 주기의 일정에서는 반대로 더 자주 실행되기도 했습니다. 정기 보고서나 수집 작업이 하루씩 비었다면 원인이 이 문제일 수 있습니다. 업데이트한 뒤에도 실행 기록을 며칠 동안 확인해 빠진 날이 없는지 보세요.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- anthropics · 2026-12-09 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Fixed recurring scheduled tasks skipping a run after a resume or restart
