---
id: ai-tools-0879
domain: ai-tools
claim: claude.ai 설정에서 Gmail·캘린더 같은 커넥터를 추가했다면, 클로드 코드를 종료했다가 다시 실행한 뒤 /mcp로 연결됐는지
  확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.youtube.com/watch?v=2i4Ej8grFqA
  author: 한범 (서울대 교수, @ProfHanBuhm)
  seen: '2026-11-29'
  quote: exit로 나갔다가 다시 실행해서 /mcp를 치면 Gmail과 캘린더가 연결된 것이 보입니다.
  source: 서울대 한범 교수의 AI 바이브코딩 (@ProfHanBuhm)
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- mcp
- 커넥터
- 클로드코드
- 설정
---
커넥터 연결은 claude.ai 웹사이트에서 합니다. 설정 > 커넥터 > 탐색으로 들어가 Gmail·캘린더·구글 드라이브·노션 등의 플러스(+)를 누르고 계정을 고르면 됩니다. 추가한 직후에는 이미 실행 중인 클로드 코드에 바로 나타나지 않습니다. 터미널에서 exit로 클로드 코드를 나갔다가 다시 실행하고, /mcp를 입력해 목록에 해당 서비스가 보이는지 확인하세요. 목록에 없으면 클로드 코드는 그 서비스를 쓰지 못합니다.
