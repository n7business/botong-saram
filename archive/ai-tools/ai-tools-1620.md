---
id: ai-tools-1620
domain: ai-tools
claim: 컴퓨터를 껐다 켠 뒤 클로드 코드 백그라운드 세션이 '실패'로 보여도 처음부터 다시 시키지 말고, 그 세션에 이어서 하라고 답장을 보내면
  저장된 대화에서 다시 시작할 수 있다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/agent-view
  author: Anthropic
  seen: '2027-01-01'
  quote: Within 48 hours, the session shows as failed.
  source: Claude Code 릴리스 노트 (CHANGELOG)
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
- 백그라운드
- 복구
- 재시작
verified_by: 공식 출처
---
컴퓨터를 끄거나 재시작하면 돌던 백그라운드 세션은 멈추지만 대화는 컴퓨터에 남아 있습니다. 마지막 진행이 48시간 이내면 에이전트 뷰에 실패(failed)로 표시되고, '이어서 해 줘'라고 답장하면 저장된 대화에서 다시 시작합니다. 48시간이 지나면 중지(stopped)로 표시됩니다. 이때는 그 줄에서 Enter를 누르고, 아래에 이어서 열겠느냐는 안내가 나오면 Enter를 한 번 더 누르세요. 대화 보관 기간이 지나 기록이 지워진 세션은 이어서 열 수 없습니다. 이어 가기 전에 어디까지 끝났는지 먼저 물어보면 같은 일을 두 번 하는 것을 줄일 수 있습니다.
