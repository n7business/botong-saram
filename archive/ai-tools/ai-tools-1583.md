---
id: ai-tools-1583
domain: ai-tools
claim: 클로드 코드의 settings.json을 직접 고친 뒤에는 /status와 claude doctor로 제대로 읽혔는지 확인해야 하며,
  쉼표 하나만 잘못돼도 파일에 적어 둔 차단 규칙과 훅이 통째로 적용되지 않을 수 있다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/settings
  author: Anthropic
  seen: '2026-12-31'
  quote: a `//` comment or a trailing comma is a syntax error
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: '2027-01-30'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 설정파일
- 권한
- 훅
- 자동화
verified_by: 공식 출처
---
클로드 코드 설정 파일은 엄격한 JSON 형식이라 마지막 항목 뒤의 쉼표나 // 메모도 오류가 됩니다. 터미널에서 대화형으로 열면 시작할 때 오류 창이 뜨지만, claude -p로 돌리는 자동 작업에는 창이 뜨지 않습니다. 이때 클로드 코드는 망가진 파일이나 값을 건너뛰고 나머지 설정으로 작업을 계속합니다. 파일 전체가 읽히지 않으면 '이 파일은 읽지 마' 같은 차단 규칙과 훅도 빠진 채 돌아갑니다. 설정을 고친 뒤에는 /status로 어떤 설정 파일이 쓰이는지 보고, 터미널에서 claude doctor를 실행해 거부된 항목이 없는지 확인하세요. 자동 작업은 오류 출력(stderr)도 로그에 남겨야 빠진 설정을 알아챌 수 있습니다.
