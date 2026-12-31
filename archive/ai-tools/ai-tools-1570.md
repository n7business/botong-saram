---
id: ai-tools-1570
domain: ai-tools
claim: VS Code에서 클로드 코드 확장을 쓰면 v2.1.283부터는 새 대화가 기본으로 자동 모드에서 시작해 묻지 않고 파일을 고치므로,
  고칠 때마다 직접 승인하려면 먼저 Manual 모드로 바꿔야 한다.
status: verified
evidence: policy
confidence: 0.93
sources:
- url: https://code.claude.com/docs/en/vs-code
  author: Anthropic
  seen: '2026-12-31'
  quote: To approve each edit first, switch to Manual mode
  source: Claude Code 공식 문서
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
- VS Code
- 권한모드
- 자동모드
verified_by: 공식 출처
---
VS Code용 클로드 코드 확장은 v2.1.283부터 기본 설정에서 대화를 자동 모드(auto mode)로 시작합니다. 이 상태에서 '오타 고쳐 줘'라고 하면 확인을 받지 않고 열려 있는 파일을 바로 수정합니다. 계약서 초안이나 홈페이지 파일처럼 한 줄씩 확인하고 싶은 자료라면 일을 시키기 전에 권한 모드를 Manual로 바꾸세요. 중요한 파일은 작업 전에 복사본을 만들어 두면 더 안전합니다.
