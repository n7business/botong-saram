# AI 결과물을 검토하며 남긴 의견은 그 자리에서 끝내지 말고 모아서 반복되는 문제끼리 묶어 규칙 후보로 만든 뒤, 사람이 고치고 승인한 것만 CLAUDE.md 같은 공용 규칙 파일에 넣어 모든 에이전트가 따르게 해야 같은 교정을 두 번 하지 않는다.

🏛 공식 발표 · Anthropic Engineering 블로그

검토 의견을 하나씩 따로 기억시키면 같은 지적이 계속 되풀이됩니다. Anthropic 팀은 리뷰 댓글 약 60개를 에이전트에게 넘겨 되풀이되는 문제를 묶고 규칙 후보를 내게 했습니다. 엔지니어가 그 후보를 고치고 승인한 뒤에야 CLAUDE.md에 넣었습니다. AI가 만든 규칙 후보를 그대로 넣지 말고 사람이 한 번 걸러야 합니다. 규칙 파일이 지나치게 길어지지 않게 관리하는 것도 함께 챙겨야 합니다.

- 근거 anecdote · 처음 2026-12-14 · 최근 확인 2026-12-14 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-14 · https://www.anthropic.com/research/migrating-api-to-rust
  > grouped the recurring problems and proposed rules
