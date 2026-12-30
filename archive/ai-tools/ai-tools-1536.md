---
id: ai-tools-1536
domain: ai-tools
claim: 맥북 덮개를 닫아 둔 밤사이 클로드 코드 사용량이 줄어든 적이 있다면 v2.1.349 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-30'
  quote: Fixed a MacBook with its lid closed sending the same long request again at
    each short wake, which used up usage overnight
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 맥북
- 사용량
- 업데이트
verified_by: 공식 출처
---
이전 버전에서는 덮개를 닫은 맥북이 잠깐씩 깨어날 때마다 같은 긴 요청을 다시 보내, 밤사이 사용량을 쓰고 작업도 실패하는 문제가 있었습니다. 이 문제는 v2.1.349에서 고쳐졌습니다. 터미널에서 claude --version으로 버전을 확인하고, 낮으면 업데이트하세요. 밤새 돌려야 하는 일이라면 덮개를 닫은 노트북에 맡기지 말고 클라우드 세션이나 클라우드 예약 작업으로 옮기는 편이 낫습니다.
