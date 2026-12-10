# 새 시스템과 기존 시스템, 또는 AI 도구 두 개를 같은 실제 업무로 나란히 비교할 때는 결제·예약·제출처럼 두 번 실행되면 곤란한 일은 한쪽에서만 처리하게 막고, 두 번 해도 되는 일만 양쪽에 맡겨야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그, 지피터스 GPTers

기존 시스템과 새 시스템에 같은 요청을 함께 넣어 비교하는 방법(섀도잉)은 흔히 요청을 두 번 처리해도 괜찮다고 가정합니다. Anthropic은 비교하는 동안에도 요청 하나가 고객의 사용 한도와 청구서에 한 번만 잡히도록 했습니다. 결제, 문자 발송, 재고 차감처럼 실제로 효과가 생기는 처리는 기존 시스템에서만 하세요. 새 시스템은 결과만 계산해 비교하게 해야 합니다.

- 근거 consensus · 처음 2026-12-10 · 최근 확인 2026-12-10 · 재검토 2027-01-10 · 검증 독립 2곳 weight 1.7

## 출처
- Anthropic Engineering · 2026-12-10 · https://www.anthropic.com/research/migrating-api-to-rust
  > We had to ensure that a request only counted once toward a customer’s limits and bill.
- 아그나르 · 2026-12-08 · https://www.gpters.org/ai-agent/post/ego-lite와-aside를-한-달-써-보고-둘-다-남긴-이유-mxd163zw
  > 예약이나 제출처럼 두 번 실행되면 곤란한 일은 한 도구에만 맡기는 원칙을 뒀어요.
