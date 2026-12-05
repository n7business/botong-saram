---
id: ai-tools-1005
domain: ai-tools
claim: 직접 AI 에이전트를 만들 때는 '삭제 금지'나 '승인 우회 금지'처럼 절대 어기면 안 되는 규칙을 지시문에만 적어 두지 말아야 한다.
  이런 규칙은 코드로 막아야 하고, 정말 중요한 규칙은 지시문과 코드 양쪽에 모두 넣어야 한다.
status: candidate
evidence: consensus
confidence: 0.7
sources:
- url: https://www.youtube.com/watch?v=AsvlDbocZVE
  author: 코드깎는노인
  seen: '2026-12-05'
  quote: 정말 중요한 규칙은 지시문으로 부탁도 하고 어길 수 없게 코드로 막아두죠.
  source: 코드깎는노인
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 바이브코딩
- 보안
- 코덱스
- 지시문
---
지시문은 AI에게 하는 부탁입니다. AI가 대체로 따르기는 하지만 반드시 지킨다는 보장은 없습니다. 코덱스를 보면 어떤 명령으로 검색할지처럼 AI가 알아서 판단해도 되는 일은 지시문으로 맡깁니다. 반면 작업 폴더 밖 수정, 인터넷 접속, 파일 강제 삭제 같은 일은 샌드박스와 승인 단계로 코드에서 막아 둡니다. '다른 도구로 승인을 우회하지 말라'처럼 정말 중요한 규칙은 지시문으로도 경고하고 코드로도 막습니다. 바이브코딩으로 업무용 에이전트를 만들 때도 '부탁할 일'과 '막아 둘 일'을 먼저 나누어 목록으로 만들어 두세요.
