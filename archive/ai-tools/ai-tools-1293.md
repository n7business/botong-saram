---
id: ai-tools-1293
domain: ai-tools
claim: 클로드 코드 백그라운드 세션은 컴퓨터가 잠자기에 들어가도 이어지지만 컴퓨터를 끄거나 재시작하면 멈추므로, 돌리는 동안에는 시스템 업데이트
  재시작이나 전원 끄기를 미뤄야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2026-12-15'
  quote: They are preserved across sleep but stop if the machine shuts down.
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
- agent-view
- background
- shutdown
verified_by: 공식 출처
---
에이전트 뷰의 백그라운드 세션은 내 컴퓨터에서 돌아갑니다. 잠자기에서 깨어나면 하던 작업이 다시 이어집니다. 하지만 컴퓨터를 끄거나 재시작하면 실행 중이던 세션은 멈춥니다. 저장된 대화는 남아 있어서 다시 열거나 답장하면 이어서 시킬 수 있습니다. 컴퓨터를 꺼 두는 동안에도 돌아야 하는 일이라면 클라우드에서 돌리는 방식을 쓰세요.
