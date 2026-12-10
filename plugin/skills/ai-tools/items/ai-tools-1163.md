# AI에게 기존 프로그램이나 업무 방식을 새로 옮기게 할 때는 '모르면 추측하지 말고 기존 것이 하던 그대로 옮기라'는 규칙을 주고, 이미 옮긴 부분도 그 규칙에 비춰 다시 점검시켜야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

AI는 기존 동작을 정확히 모르면 그럴듯하게 짐작해 채워 넣는다. Anthropic에서는 AI가 기존 동작을 짐작한 사례가 나오자 엔지니어가 '기존 것이 하던 그대로 옮긴다'를 규칙으로 정했다. 그 뒤 AI가 기존 코드를 이 규칙과 대조해 짐작에 기댄 곳을 7곳 더 찾아냈다. 규칙을 만든 뒤에는 앞으로 할 작업에만 적용하지 말고, 이미 끝난 작업도 그 규칙으로 다시 훑게 해야 한다.

- 근거 anecdote · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-11 · https://www.anthropic.com/research/migrating-api-to-rust
  > an engineer made it a rule to port exactly what Python did.
