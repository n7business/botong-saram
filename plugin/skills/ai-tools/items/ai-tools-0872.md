# AI 에이전트에게는 실제 고객에게 영향이 없는 격리된 시험 환경에서 마음껏 시도하고 실패하게 두고, 사람은 실제로 반영하기 직전의 수정안만 검토하면 검토 시간을 아낄 수 있다.

🏛 공식 발표 · Anthropic Engineering 블로그

AI가 시도할 때마다 사람이 검토하고 배포까지 거치게 하면 피드백 한 번에 몇 시간에서 며칠이 걸립니다. Anthropic은 에이전트마다 클라우드 샌드박스를 주고, 1초 안에 끝나는 비교 검사를 돌리게 했습니다. 그러자 틀린 추측 하나에 드는 비용이 몇 초로 줄었고 사용자에게는 아무 영향이 없었습니다. 사람은 실제 반영 직전에 수정안을 검토하고, 그 차이가 버그인지 의도한 변경인지처럼 검사로는 답할 수 없는 질문에 집중했습니다.

- 근거 anecdote · 처음 2026-11-29 · 최근 확인 2026-11-29 · 재검토 —

## 출처
- Anthropic Engineering · 2026-11-29 · https://www.anthropic.com/research/migrating-api-to-rust
  > Inside the sandbox, a wrong guess cost an agent only a few seconds and had no impact on users.
