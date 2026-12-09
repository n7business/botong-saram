---
id: ai-tools-1136
domain: ai-tools
claim: 슬랙에서 '@Claude'를 불러 버그 신고를 넘기고 수정안(PR)을 받는 Claude Tag는 Team·Enterprise 요금제에서만
  쓸 수 있으므로, 개인 Pro·Max 요금제로는 이 기능을 기대하지 말아야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: on Team and Enterprise plans
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-06'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 슬랙
- Claude Tag
- 요금제
verified_by: 공식 출처
mentions: 1
---
Claude Tag를 쓰면 팀 슬랙에서 '@Claude'를 부르며 버그 내용을 남길 때 코드 수정안(풀 리퀘스트)을 받을 수 있습니다. 공식 문서에 따르면 이 기능은 Team과 Enterprise 요금제에서만 제공됩니다. 직원들이 슬랙으로 바로 수정 요청을 넣는 방식을 쓰려면 요금제를 Team 이상으로 정해야 합니다. 그렇지 않으면 GitHub Actions로 이슈를 분류하게 하는 방법을 따로 검토해야 합니다.
