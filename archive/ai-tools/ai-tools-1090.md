---
id: ai-tools-1090
domain: ai-tools
claim: 클로드 코드에서 어제 하던 대화를 이어 가려면 새로 처음부터 설명하지 말고 '/resume'으로 이전 대화를 불러오면 된다. 계정을 바꾸거나
  다시 로그인할 때는 세션 안에서 '/login'을 입력하면 된다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://code.claude.com/docs/en/quickstart
  author: Anthropic
  seen: '2026-12-09'
  quote: Type `/help` for available commands or `/resume` to continue a previous conversation.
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
- resume
- login
verified_by: 공식 출처
---
클로드 코드는 로그인 정보를 저장해 두므로 매번 로그인하지 않아도 됩니다. 실행 중인 세션에서 '/resume'을 입력하면 이전 대화를 골라 이어 갈 수 있습니다. 구독 계정과 API 계정을 오가야 하거나 인증이 풀렸다면 '/login'으로 다시 로그인하면 됩니다. 쓸 수 있는 명령 전체는 '/help'로 볼 수 있습니다.
