---
id: ai-tools-1515
domain: ai-tools
claim: 클로드 코드에서 같은 대화를 터미널 창 두 개로 동시에 이어서 쓰지 말고, 창마다 --fork-session으로 사본을 만들어야 나중에
  메시지가 빠지는 일을 막을 수 있다.
status: candidate
evidence: consensus
confidence: 0.75
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-분기-branch와-worktree-중-파일까지-나누는-방법은-my6kmq7f
  author: 지피터스_강지인
  seen: '2026-12-29'
  quote: 나중에 다시 열었을 때 일부 메시지가 빠질 수 있어요.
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
- 세션관리
- 대화기록
---
터미널 창 2개에서 같은 세션을 동시에 열면 두 창의 메시지가 대화 기록 1개에 함께 저장됩니다. 그러면 나중에 다시 열었을 때 일부 메시지가 빠질 수 있습니다. 먼저 대화창에서 '/rename 이름'으로 원본에 이름을 붙여 두세요. 그다음 각 터미널에서 'claude --resume 이름 --fork-session'을 실행하면 창마다 대화 사본이 따로 생깁니다. 이 방법은 대화만 나누므로 파일도 따로 고치려면 작업 폴더를 별도로 나눠야 합니다.
