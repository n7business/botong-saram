# 고객 데이터가 걸린 옛것·새것 비교를 AI에게 맡길 때는 고객 원문을 넘기지 말고, 어느 단계에서 몇 번째 글자부터 달라졌는지, 길이가 얼마나 다른지 같은 '차이의 모양'만 기록해 넘겨도 원인을 찾을 수 있다.

🏛 공식 발표 · Anthropic Engineering 블로그

Anthropic은 고객 요청과 답변을 읽지 않으면서 새 API와 옛 API를 비교해야 했습니다. 그래서 내용 대신 차이가 난 단계, 위치, 길이만 작은 기록으로 남겼습니다. 같은 오류는 같은 '지문'을 남기므로 이 기록만으로도 오류를 종류별로 묶고 에이전트에게 고치게 할 수 있었습니다. 에이전트는 기록을 보고 원인을 추측한 뒤 직접 만든 예시 데이터로 같은 차이를 재현해 확인했습니다. 고객 정보를 AI에 보내지 않아도 되므로 개인정보 보호와 오류 수정을 함께 챙길 수 있습니다.

- 근거 observed · 처음 2026-12-14 · 최근 확인 2026-12-14 · 재검토 2027-01-13 · 검증 실무자 실측(단일 출처)

## 출처
- Anthropic Engineering · 2026-12-14 · https://www.anthropic.com/research/migrating-api-to-rust
  > instead of looking at text, we recorded the shape of each difference
