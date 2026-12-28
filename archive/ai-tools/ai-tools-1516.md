---
id: ai-tools-1516
domain: ai-tools
claim: 클로드 코드로 새 워크트리를 열었다면 작업을 시키기 전에 최근 수정한 내용이 들어 있는지 확인해야 하며, 원격 저장소의 기본 브랜치에
  반영하지 않은 수정은 빠져 있을 수 있다.
status: candidate
evidence: consensus
confidence: 0.75
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-분기-branch와-worktree-중-파일까지-나누는-방법은-my6kmq7f
  author: 지피터스_강지인
  seen: '2026-12-29'
  quote: 그 변경을 팀의 기본 브랜치에 반영하기 전에 새 워크트리를 열면 이전 일정표가 보일 수 있어요.
  source: 지피터스 GPTers
first_seen: '2026-12-29'
last_confirmed: '2026-12-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- worktree
- 깃
- 버전관리
---
원격 저장소가 있으면 클로드 코드는 기본 설정에서 그 저장소의 기본 브랜치를 기준으로 새 워크트리를 만듭니다. 그래서 내 컴퓨터에서만 고치고 아직 반영하지 않은 내용은 새 폴더에 보이지 않을 수 있습니다. 원격 저장소가 없으면 내 컴퓨터에서 현재 선택한 커밋이 기준이 됩니다. 새 창을 열면 먼저 최근에 바꾼 날짜나 시간을 읽어 달라고 해서 최신 내용인지 확인하세요. 작업 폴더의 전체 경로와 브랜치 이름도 함께 물으면 두 창을 헷갈리지 않습니다.
