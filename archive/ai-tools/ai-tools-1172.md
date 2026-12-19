---
id: ai-tools-1172
domain: ai-tools
claim: 클로드 코드에서 파일을 고칠 때마다 서식을 맞추거나 커밋 전에 검사를 돌리는 일을 매번 지시하고 있다면, 훅(Hooks)으로 등록해 두면
  클로드 코드가 해당 동작 전후에 알아서 실행한다.
status: verified
evidence: policy
confidence: 0.75
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-11'
  quote: Hooks let you run shell commands before or after Claude Code actions
  source: Claude Code 공식 문서
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: '2027-01-10'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 훅
- 자동화
verified_by: 공식 출처
mentions: 1
---
훅은 클로드 코드가 어떤 동작을 하기 전이나 한 뒤에 정해 둔 셸 명령을 자동으로 실행하는 기능입니다. 공식 문서는 파일을 고칠 때마다 자동으로 서식을 맞추거나 커밋 전에 검사(lint)를 돌리는 예를 듭니다. 매번 '고친 뒤 정리해 줘'라고 말하는 대신 한 번 등록해 두면 빠뜨리지 않고 실행됩니다. 다만 훅은 실제 명령을 실행하므로 등록할 명령이 무엇을 하는지 미리 확인해야 합니다.
