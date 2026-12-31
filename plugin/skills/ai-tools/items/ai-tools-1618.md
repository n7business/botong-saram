# 클로드 코드 백그라운드 세션은 화면에서 나가도 계속 돌아가므로, 반복 작업까지 완전히 끝내려면 /exit가 아니라 그 세션 안에서 /stop을 실행해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

백그라운드 세션에 들어가 있을 때 왼쪽 화살표, Ctrl+Z, /exit, Ctrl+C 두 번은 모두 화면에서 빠져나오는 동작일 뿐입니다. 세션은 뒤에서 계속 돌고 구독 사용량도 계속 씁니다. /loop로 걸어 둔 반복 작업도 다음 차례가 되면 그대로 실행됩니다. 정말 끝내려면 세션 안에서 /stop을 입력하세요. 에이전트 뷰(claude agents) 목록에서는 세션을 고르고 Ctrl+X를 한 번 누르면 멈춥니다. 2초 안에 한 번 더 누르면 세션이 목록에서 삭제되니 주의하세요.

- 근거 policy · 처음 2027-01-01 · 최근 확인 2027-01-01 · 재검토 2027-01-31 · 검증 공식 출처

## 출처
- Anthropic · 2027-01-01 · https://code.claude.com/docs/en/agent-view
  > Detaching never stops a background session
