---
id: ai-tools-1056
domain: ai-tools
claim: 클로드 코드는 작업하면서 배운 내용을 자동 메모리(auto memory)에 스스로 저장해 다음 세션에서도 쓰므로, 클로드 코드를 쓴다면
  별도의 기억 도구부터 붙이지 않아도 된다.
status: verified
evidence: policy
confidence: 0.7
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-08'
  quote: saving learnings across sessions without you writing anything
  source: Claude Code 공식 문서
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: '2027-01-07'
supersedes: ai-tools-1043
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 메모리
- CLAUDE.md
verified_by: 공식 출처
---
클로드 코드는 매 세션 시작 때 CLAUDE.md를 읽고, 작업하면서 알게 된 내용을 자동 메모리에 저장해 다음 세션에서도 씁니다. 사용자가 따로 적어 주지 않아도 됩니다. 그래서 '새 창을 열면 처음부터 다시 시작한다'는 문제는 클로드 코드에서는 기본 기능으로 어느 정도 해결됩니다. 다만 끝까지 지켜야 할 규칙은 자동 메모리에 맡기지 말고 CLAUDE.md에 직접 적어 두세요. 다른 코딩 도구를 쓴다면 기억 도구가 여전히 필요할 수 있습니다.
