---
id: ai-tools-1006
domain: ai-tools
claim: 코덱스에 주는 프로젝트 규칙 파일(agent.md)은 짧게 유지해야 한다. 상위 폴더부터 모은 규칙이 한국어 기준 약 1만 자를 넘으면
  넘는 부분은 잘려 AI가 읽지 않는다.
status: verified
evidence: observed
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=AsvlDbocZVE
  author: 코드깎는노인
  seen: '2026-12-05'
  quote: 한국어 기준 약 1만 자를 넘는 부분은 잘라내고 읽지 않는다.
  source: 코드깎는노인
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-01-04'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 코덱스
- AGENTS.md
- 규칙파일
- 컨텍스트
verified_by: 실무자 실측(단일 출처)
---
코덱스는 최상위 프로젝트 폴더부터 현재 작업 폴더까지 내려가면서 규칙 파일을 모두 모아 AI에게 보냅니다. 다만 너무 길어지지 않도록 한국어 기준 약 1만 자를 넘는 부분은 잘라내고 읽지 않습니다. 그래서 뒤쪽에 적은 규칙은 아예 전달되지 않을 수 있습니다. 규칙 파일에는 '테스트는 npm test', 'vendor 폴더는 건드리지 마'처럼 꼭 필요한 짧은 규칙만 남기세요. 중요한 규칙은 파일 앞쪽에 두는 것이 안전합니다.
