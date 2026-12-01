---
id: ai-tools-0943
domain: ai-tools
claim: AI 코딩 도구로 고쳐도 버그가 계속 남는다면 코드만 거듭 고쳐 달라고 하지 말고, AI가 직접 개발 서버와 브라우저를 열어 클릭하고
  콘솔·네트워크 기록을 확인하며 재현·진단하게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://www.gpters.org/vibe-coding/post/바이브코딩-gemini-antigravity로-3d-실시간-온라인-서재-만들고-배포한-과정-프롬프트-전략디버-mx4prigo
  author: blackowlpipi
  seen: '2026-12-02'
  quote: ‘자율 재현 및 진단 단계’를 프롬프트에 넣는 방식 이 훨씬 정확했습니다.
  source: 지피터스 GPTers
first_seen: '2026-12-02'
last_confirmed: '2026-12-02'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 디버깅
- AI코딩
- 재현
- 브라우저검증
---
같은 버그를 두고 '고쳐 줘'만 반복하면 AI는 원인을 모른 채 추측으로 코드를 바꿉니다. 브라우저를 직접 조작할 수 있는 AI 코딩 도구라면 프롬프트에 '자율 재현 및 진단 단계'를 넣습니다. 개발 서버를 띄우고, 문제 동작을 직접 클릭해 재현하고, 콘솔 오류와 네트워크 요청을 확인한 뒤 원인을 말하게 하는 것입니다. 화자 사례에서는 이 방식으로 로그인 연동 뒤 화면이 갱신되지 않던 문제와 보안 규칙 때문에 저장이 거부되던 원인 두 가지를 함께 찾았습니다.
