# 클로드 코드의 빠른 모드는 대화 도중이 아니라 세션을 시작할 때 켜야 한다. 처음 켜는 순간 그때까지의 대화 전체가 빠른 모드 요금으로 다시 청구된다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

대화 중에 빠른 모드를 처음 켜면 그때까지 쌓인 대화가 빠른 모드 요금의 캐시 쓰기로 청구된다. 대화가 길수록 이 비용이 커지고, 빠른 모드를 껐다 켤 때마다 대화의 일부나 전부가 또 청구된다. 빠르게 주고받아야 하는 작업이라면 새 세션을 열자마자 /fast로 켜고, 중간에 자주 바꾸지 않는 것이 좋다. 여러 세션을 동시에 돌리는 팀이라면 설정에 fastModePerSessionOptIn: true를 넣어 모든 세션이 빠른 모드가 꺼진 상태로 시작하게 할 수 있다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://code.claude.com/docs/en/fast-mode
  > enable fast mode at the start of a session rather than switching mid-conversation.
