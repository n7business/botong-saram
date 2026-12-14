# AI 에이전트가 사본(샌드박스)에서 통과시킨 수정도 실제 운영에 반영한 뒤, 같은 종류의 실제 데이터에서 그 오류가 정말 사라졌는지 다시 확인해야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

사본 환경은 빠르지만 실제 운영과 설정이 완전히 같지 않습니다. 에이전트가 스스로 만든 예시로만 시험하기 때문에, 사본에서는 통과해도 실제로는 오류가 남을 수 있습니다. 앤트로픽은 수정을 반영한 판과 반영하지 않은 판을 비교했습니다. 이때 같은 모델·같은 기능을 쓴 요청끼리 묶어 오류 흔적이 얼마나 자주 나오는지 셌습니다. 오류가 남아 있으면 그 증거를 들고 사본 단계로 돌아가 다시 고치게 했습니다.

- 근거 anecdote · 처음 2026-12-15 · 최근 확인 2026-12-15 · 재검토 —

## 출처
- Anthropic Engineering · 2026-12-15 · https://www.anthropic.com/research/migrating-api-to-rust
  > sometimes a fix passed in the sandbox and production still showed the difference.
