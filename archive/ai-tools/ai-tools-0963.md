---
id: ai-tools-0963
domain: ai-tools
claim: 클로드 코드에 매번 같은 작업 규칙을 설명하고 있다면, 프로젝트 폴더 맨 위에 CLAUDE.md 파일을 만들어 규칙을 적어 두면 된다.
  클로드 코드는 세션을 시작할 때마다 이 파일을 읽는다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic (Claude Code Docs)
  seen: '2026-12-05'
  quote: Claude Code reads at the start of every session.
  source: Claude Code 공식 문서
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-01-04'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- CLAUDE.md
- 규칙
- 메모리
verified_by: 공식 출처
---
CLAUDE.md는 프로젝트 폴더 맨 위에 두는 마크다운 파일입니다. 클로드 코드는 세션을 시작할 때마다 이 파일을 읽습니다. 작성 기준, 쓰기로 정한 도구, 검토 점검표처럼 매번 반복해서 알려 주던 내용을 여기에 적어 두면 됩니다. 이 설정은 터미널·데스크톱 앱·웹 등 어디서 열어도 똑같이 적용됩니다. 다른 AI 코딩 도구용 AGENTS.md가 이미 있다면 CLAUDE.md 대신 그 파일을 읽게 할 수도 있습니다.
