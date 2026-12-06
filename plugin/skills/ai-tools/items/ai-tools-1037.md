# AI 수정안을 거절했다면 거절한 이유와 올바른 해결 방향을 AI에게 메모로 남기게 해야 같은 실수를 두 번 바로잡지 않아도 된다.

🏛 공식 발표 · Anthropic Engineering 블로그

AI가 낸 수정안이나 결과물을 사람이 거절했다면 거절로 끝내지 말아야 합니다. 무엇을 결정했는지, 왜 그렇게 정했는지, 올바른 해결 방향은 무엇인지 세 가지를 AI 메모(기억 파일·규칙 파일)에 남기게 하세요. 그러면 다음 작업에서 같은 문제가 다른 모습으로 다시 나타나도, AI는 메모를 보고 이미 알려진 문제라는 것을 알아차립니다. 새 임시방편을 또 만드는 대신 기존 결정을 따릅니다. 앤트로픽은 이 방식으로 엔지니어가 같은 수정을 두 번 하지 않게 했습니다. 쌓인 검토 의견은 AI가 주기적으로 묶어서 공통 규칙 후보로 제안하게 할 수도 있습니다.

- 근거 observed · 처음 2026-12-07 · 최근 확인 2026-12-07 · 재검토 2027-01-06 · 검증 실무자 실측(단일 출처)

## 출처
- Anthropic Engineering (Lance Martin 외) · 2026-12-07 · https://www.anthropic.com/research/migrating-api-to-rust
  > We didn’t want engineers to have to make the same correction twice
