# AI에게 문제 해결을 맡길 때는 실제 업무에 영향이 없는 연습용 공간에서 마음껏 시도하고 실패하게 두고, 실제 시스템에 반영하기 직전에만 사람이 검토하는 관문을 두어야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

모든 시도마다 사람이 검토하고 반영하게 하면 결과를 받기까지 몇 시간에서 며칠이 걸린다. Anthropic은 AI를 따로 떨어진 작업 공간으로 옮겨, 틀린 추측이 몇 초 손해로 끝나고 사용자에게는 영향이 없게 했다. 실제 시스템으로 넘어가는 수정만 사람이 검토하게 하자, 엔지니어는 추측이 아니라 제안된 수정과 자동 검사가 답할 수 없는 판단에만 시간을 쓸 수 있었다. 작은 사업장도 AI 자동화는 복사본이나 시험용 파일에서 먼저 돌리고, 실제 장부·고객 데이터에 반영하기 전에 사람이 확인해야 한다.

- 근거 anecdote · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-11 · https://www.anthropic.com/research/migrating-api-to-rust
  > The seam between the inner and outer loops was a good checkpoint for human review.
