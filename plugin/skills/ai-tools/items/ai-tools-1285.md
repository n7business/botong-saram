# AI 답변이 들어가는 업무 흐름을 옛것과 새것으로 나란히 비교할 때는 AI를 한 번만 돌리고, 그 답을 양쪽에 똑같이 넣어야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

AI는 같은 질문에도 매번 조금씩 다르게 답합니다. 그래서 옛 흐름과 새 흐름이 각자 AI를 부르면, 결과가 다를 때 원인이 새 흐름의 오류인지 AI 답변의 차이인지 가릴 수 없습니다. 앤트로픽은 API를 옮기면서 모델을 한 번만 돌리고, 그 답을 새 버전에 그대로 다시 넣어 비교했습니다. 비교 도구가 '저절로 달라지는 부분은 무시'하도록 되어 있다면 조심해야 합니다. AI 답변 전체가 무시 대상이 되어 그 안의 오류까지 함께 놓칩니다.

- 근거 anecdote · 처음 2026-12-15 · 최근 확인 2026-12-15 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-15 · https://www.anthropic.com/research/migrating-api-to-rust
  > we ran the model once and replayed the model output to Rust.
