---
id: ai-tools-1296
domain: ai-tools
claim: 클로드 코드 세션 여러 개가 같은 메모리를 함께 쓴다면 v2.1.347 이상으로 업데이트해야 한다. 그 전 버전에서는 클로드가 읽지 않은
  메모리나 다른 세션이 MEMORY.md에 추가한 줄을 덮어쓸 수 있었다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-15'
  quote: Fixed Claude overwriting saved memories that it hadn't read, or lines that
    another session had added to `MEMORY.md`
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-15'
last_confirmed: '2026-12-15'
review_by: '2027-01-14'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- memory
- multi-session
- 2.1.347
verified_by: 공식 출처
---
업무용 정보를 클로드 메모리에 쌓아 두고 세션 여러 개를 동시에 돌리는 경우라면 주의해야 합니다. v2.1.347 전 버전에서는 한 세션이 다른 세션이 추가한 메모리 줄을 덮어써서 지울 수 있었습니다. 업데이트한 뒤에도 중요한 사업자 정보나 규칙은 메모리에만 두지 말고 따로 백업해 두세요. 업데이트 전에 여러 세션을 동시에 돌렸다면 MEMORY.md에서 빠진 줄이 없는지 한 번 확인하세요.
