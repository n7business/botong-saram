---
id: ai-tools-1514
domain: ai-tools
claim: 클로드 코드로 같은 페이지의 시안 두 개를 만들어 비교하려면 대화만 복사하는 /branch가 아니라 작업 폴더까지 나누는 --worktree를
  써야 앞 시안이 덮어쓰이지 않는다.
status: candidate
evidence: consensus
confidence: 0.8
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-분기-branch와-worktree-중-파일까지-나누는-방법은-my6kmq7f
  author: 지피터스_강지인
  seen: '2026-12-29'
  quote: /branch 로 대화를 나눠도 클로드 코드는 같은 폴더의 같은 파일 을 편집해요.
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
- 세션분기
- 시안비교
---
/branch는 그때까지의 대화만 복사하고, 두 대화는 같은 폴더의 같은 파일을 고칩니다. 그래서 새 대화에서 버튼 위치를 바꾸면 먼저 만든 시안이 바뀌어 버립니다. 시안을 각각 파일로 남기려면 터미널 창을 두 개 열고 'claude --worktree button-top', 'claude --worktree button-bottom'처럼 서로 다른 이름으로 실행하세요. 같은 이름을 다시 쓰면 기존 작업 폴더가 열리니 새 시안에는 새 이름을 씁니다. 깃 워크트리를 만들려면 커밋이 최소 1개 있어야 합니다. 문구나 방향만 비교하고 파일은 고치지 않는다면 /branch로 충분합니다.
