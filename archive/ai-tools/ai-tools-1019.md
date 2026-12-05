---
id: ai-tools-1019
domain: ai-tools
claim: 클로드 코드 클라우드 세션에서 한글 이름의 파일을 첨부했는데 클로드가 그 파일을 이름으로 알아보지 못했다면, 2.1.337 이상으로 업데이트해야
  한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-06'
  quote: Fixed Claude not recognizing attached files by name in cloud sessions when
    the name has non-English letters
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: '2027-01-05'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 클라우드세션
- 한글파일명
- 업데이트
verified_by: 공식 출처
---
예전 버전의 클로드 코드 클라우드 세션은 '보고서.txt'처럼 영어가 아닌 글자가 들어간 파일을 첨부하면 그 파일을 이름으로 알아보지 못했다. 2.1.337에서 이 문제가 고쳐졌다. 한글 파일명으로 업무 자료를 주고받는다면 먼저 버전을 확인해야 한다. 업데이트할 수 없는 환경이라면 첨부 전에 파일 이름을 영문으로 바꿔 두면 된다.
