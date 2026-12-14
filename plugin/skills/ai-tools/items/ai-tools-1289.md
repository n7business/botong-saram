# 느린 옛 프로그램의 일부만 새 도구로 바꿔 옛것에 붙여 쓸 때는, 얻는 속도 이득이 두 시스템을 오가며 생기는 복잡함과 부담보다 큰지 먼저 따져야 한다.

🏛 공식 발표 · Anthropic Engineering 블로그

앤트로픽은 처음에 느린 부분만 Rust로 다시 써서 기존 Python 프로그램에서 불러 쓰게 했습니다. CPU 사용량은 8~10% 줄었지만, 글자 조각 하나가 두 언어 사이를 세 번씩 오가면서 새로운 부담이 생겼습니다. 결국 이 이득은 늘어난 복잡함만큼 가치가 없다고 판단했고, 전체를 옮기는 쪽으로 방향을 바꿨습니다. 옛 엑셀이나 프로그램을 일부만 AI로 고쳐 붙일 때도 연결 부분이 오히려 일을 늘리지 않는지 확인해야 합니다.

- 근거 observed · 처음 2026-12-15 · 최근 확인 2026-12-15 · 재검토 2027-01-14 · 검증 실무자 실측(단일 출처)

## 출처
- Anthropic Engineering · 2026-12-15 · https://www.anthropic.com/research/migrating-api-to-rust
  > In our case, the gains didn’t justify the added complexity.
