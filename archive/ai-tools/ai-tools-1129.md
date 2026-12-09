---
id: ai-tools-1129
domain: ai-tools
claim: 클로드 코드에 매번 같은 업무 규칙을 다시 설명하고 있다면 프로젝트 폴더 맨 위에 CLAUDE.md 파일을 만들어 규칙을 적어 두면 된다.
  클로드 코드는 세션을 시작할 때마다 이 파일을 읽는다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/overview
  author: Anthropic
  seen: '2026-12-10'
  quote: Claude Code reads at the start of every session
  source: Claude Code 공식 문서
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: '2027-01-09'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- CLAUDE.md
- 업무규칙
- 설정
verified_by: 공식 출처
---
CLAUDE.md는 프로젝트 폴더 맨 위(루트)에 두는 마크다운 파일입니다. 클로드 코드는 세션을 시작할 때마다 이 파일을 먼저 읽습니다. 작성 기준, 정해 둔 방식, 자주 쓰는 도구, 검토 체크리스트 같은 고정 규칙을 여기에 적어 두면 대화마다 다시 설명하지 않아도 됩니다. 작업 중에 저절로 쌓이는 자동 메모리와 달리, 이 파일은 사람이 직접 쓰고 고치는 지시문입니다. 그래서 반드시 지켜야 할 회사 규칙은 이 파일에 두는 것이 좋습니다.
