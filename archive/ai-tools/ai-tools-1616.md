---
id: ai-tools-1616
domain: ai-tools
claim: 클로드 코드 화면 아래에 'Auto-update failed'가 떠도 하던 일은 계속해도 되며, 업데이트를 마치거나 실패 원인을 보려면
  claude doctor가 아니라 claude update를 실행해야 한다.
status: verified
evidence: policy
confidence: 0.87
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: To finish the update or see why it failed, run `claude update` in your shell
    instead.
  source: Claude Code 공식 문서
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 업데이트
- 오류해결
verified_by: 공식 출처
---
이 빨간 문구는 클로드 코드가 뒤에서 스스로 업데이트하려다 설치하지 못했다는 뜻입니다. 지금 쓰는 버전은 그대로 작동하므로 작업을 멈출 필요는 없습니다. 문구는 claude doctor를 실행하라고 안내하지만, 거기에는 실패한 날짜만 나오고 원인은 나오지 않습니다. 터미널에서 claude update를 실행하면 업데이트가 마무리되거나 실패한 이유가 오류로 표시됩니다. 내려받다가 연결이 끊겼다는 오류라면 한 번 더 실행하거나 더 빠른 인터넷에서 다시 시도하세요.
