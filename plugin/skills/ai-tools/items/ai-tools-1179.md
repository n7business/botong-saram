# 클로드 코드 자동 모드에서 'this session isn't eligible' 안내가 뜬 뒤 Enter를 누르면 안전 검사 요청이 토큰 사용량으로 청구되므로, 중간에 낀 게이트웨이나 프록시가 원인인지 먼저 확인해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

Pro·Max·Ultra·Team 요금제에서는 이 안내가 나오지 않는다. 안내가 뜨는 경우는 대부분 API 키로 쓰면서 클로드 코드와 API 사이에 LLM 게이트웨이나 프록시가 있을 때다. 이때 Enter를 누르면 클로드 코드가 안전 검사를 직접 요청하고, 그 요청이 예전처럼 토큰 사용량으로 청구된다. Esc를 누르면 해당 동작이 실행되지 않는다. 지금 세션 상태는 /status의 'Auto mode server' 줄에서 확인할 수 있다. Enabled면 서버가 검사하고, Disabled면 클로드 코드가 직접 검사하는 상태로 넘어간 것이다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://code.claude.com/docs/en/auto-mode-classifier-billing
  > On a Pro, Max, Ultra, or Team plan, you never see the notice.
