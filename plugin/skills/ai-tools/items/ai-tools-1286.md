# AI 에이전트에게 오류를 고치게 했다면, 고치기 전 코드에서는 실패하고 고친 뒤에는 통과하는 시험을 하나 함께 추가하게 해야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

AI가 '고쳤다'고 해도 정말 그 오류를 잡았는지는 따로 증명해야 합니다. 앤트로픽의 에이전트는 먼저 문제를 일으키는 요청을 직접 만들어 차이를 재현했습니다. 그다음 두 버전의 결과가 같아질 때까지 고치고, 옛 코드에서는 실패하고 새 코드에서는 통과하는 시험을 남겼습니다. 이 시험이 있으면 같은 오류가 다시 생겼을 때 자동으로 드러납니다. 재현하지 못한 추측성 수정은 받아들이지 않는 편이 안전합니다.

- 근거 anecdote · 처음 2026-12-15 · 최근 확인 2026-12-15 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-15 · https://www.anthropic.com/research/migrating-api-to-rust
  > added a test that failed on the old code and passed on the new
