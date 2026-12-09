# 서버 로그나 오류 기록을 매번 눈으로 훑지 말고 'tail -200 app.log | claude -p "이상한 점 있으면 알려 줘"'처럼 클로드 코드에 파이프로 넘겨 점검을 맡기면 된다.

🏛 공식 발표 · Claude Code 공식 문서

클로드 코드는 다른 명령의 출력을 이어 받아 처리할 수 있습니다. 로그 마지막 몇백 줄을 'claude -p'에 넘기면서 무엇을 찾을지 적어 두면 이상 징후를 골라 줍니다. 같은 방식으로 바뀐 파일 목록을 넘겨 보안 문제를 검토하게 할 수도 있습니다. 예약 실행으로 돌린다면 실패했을 때 알 수 있도록 종료 코드를 확인하게 해 두어야 합니다.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-09 · https://code.claude.com/docs/en/overview
  > Claude Code is composable and follows the Unix philosophy. Pipe logs into it, run it in CI
