---
id: ai-tools-1608
domain: ai-tools
claim: 끝난 프로젝트의 클로드 코드 기록을 claude purge로 한꺼번에 지울 때는 자동 메모리와 프로젝트 설정까지 사라지므로, 먼저 --dry-run을
  붙여 무엇이 지워지는지 확인해야 한다.
status: candidate
evidence: consensus
confidence: 0.8
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-삭제-하나만-지우는-법과-30일-자동-삭제-기간-바꾸기-my9qb10q
  author: 지피터스_강지인
  seen: '2026-12-31'
  quote: --dry-run 을 붙여 무엇이 지워지는지만 보세요.
  source: 지피터스 GPTers
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- claude purge
- 기록삭제
- 컴퓨터교체
---
claude purge는 한 프로젝트의 대화 기록뿐 아니라 자동 메모리, 할 일 목록, 파일 수정 이력, 입력 기록, ~/.claude.json에 저장된 그 프로젝트의 설정 항목까지 지웁니다. 먼저 'claude purge 폴더경로 --dry-run'으로 삭제 대상만 확인하세요. 실제로 지울 때는 삭제 계획을 보여 준 뒤 y를 입력해야 진행됩니다. --all을 붙이면 모든 프로젝트의 기록이 지워지므로 컴퓨터를 남에게 넘기기 전처럼 전부 정리할 때만 쓰세요. 붙여 넣은 이미지는 이 명령으로 지워지지 않고 보관 기간이 지나야 자동으로 지워지며, v2.1.288 전 버전에서는 명령이 claude project purge입니다.
