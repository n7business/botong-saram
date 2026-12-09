---
id: ai-tools-1089
domain: ai-tools
claim: 서버 로그나 오류 기록을 매번 눈으로 훑지 말고 'tail -200 app.log | claude -p "이상한 점 있으면 알려 줘"'처럼
  클로드 코드에 파이프로 넘겨 점검을 맡기면 된다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-09'
  quote: Claude Code is composable and follows the Unix philosophy. Pipe logs into
    it, run it in CI
  source: Claude Code 공식 문서
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- claude -p
- 로그
- 자동화
verified_by: 공식 출처
---
클로드 코드는 다른 명령의 출력을 이어 받아 처리할 수 있습니다. 로그 마지막 몇백 줄을 'claude -p'에 넘기면서 무엇을 찾을지 적어 두면 이상 징후를 골라 줍니다. 같은 방식으로 바뀐 파일 목록을 넘겨 보안 문제를 검토하게 할 수도 있습니다. 예약 실행으로 돌린다면 실패했을 때 알 수 있도록 종료 코드를 확인하게 해 두어야 합니다.
