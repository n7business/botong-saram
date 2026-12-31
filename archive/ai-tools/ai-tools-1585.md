---
id: ai-tools-1585
domain: ai-tools
claim: 클로드 코드 /usage의 Stats에 나온 토큰 합계로 사용량을 따져 왔다면, 실제보다 두세 배 많게 표시되던 문제가 고쳐진 v2.1.354
  이상으로 업데이트한 뒤 다시 확인해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-31'
  quote: Fixed `/usage` Stats showing token totals two to three times too high
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 사용량
- 토큰
- 업데이트
verified_by: 공식 출처
---
v2.1.354 이전에는 /usage의 Stats 화면이 토큰 합계를 실제보다 두세 배 높게 보여 주는 문제가 있었습니다. 이 숫자로 직원별 사용량이나 요금제 변경을 판단했다면 업데이트한 뒤 다시 보세요. 업데이트 뒤 합계가 갑자기 줄어도 사용량이 줄어든 것이 아니라 계산이 바로잡힌 것일 수 있습니다. 지난 기록은 대화 기록 파일이 컴퓨터에 남아 있는 날짜만 고쳐집니다. 그래서 오래된 날짜의 숫자는 여전히 부풀려져 있을 수 있으니 업데이트 전후 수치를 그대로 비교하지 마세요.
