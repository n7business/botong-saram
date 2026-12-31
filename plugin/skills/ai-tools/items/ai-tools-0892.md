# AI 프롬프트를 자동으로 만드는 업무 도구를 고쳤다면 오류가 안 났다고 넘어가지 말고, 고치기 전과 후에 AI로 넘어가는 프롬프트 내용이 똑같은지 직접 비교해야 한다.

⚠️ 다시 확인 필요 · Anthropic Engineering 블로그

보통 프로그램은 잘못된 값이 들어가면 어딘가에서 오류가 납니다. 그런데 AI는 거의 어떤 프롬프트든 받아들입니다. 그래서 프롬프트 일부가 빠지거나 몇 글자만 달라져도 오류 없이 답만 조금 달라집니다. 견적 안내나 서류 초안을 프롬프트 틀로 만드는 도구를 고쳤다면, 같은 입력으로 만들어진 프롬프트를 고치기 전 판과 비교해 보세요. Anthropic 사례에서는 프롬프트에 도구 설명이 빠져도 요청은 성공했습니다.

- 근거 observed · 처음 2026-11-30 · 최근 확인 2026-11-30 · 재검토 2026-12-30 · 검증 실무자 실측(단일 출처)

## 출처
- Anthropic Engineering · 2026-11-30 · https://www.anthropic.com/research/migrating-api-to-rust
  > even a small deviation can change its reply without triggering an error
