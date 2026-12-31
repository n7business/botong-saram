---
id: ai-tools-1573
domain: ai-tools
claim: 윈도우에서 클로드 코드를 설치하다 '32-bit Windows를 지원하지 않는다'는 오류가 나면 PC를 바꾸기 전에, 시작 메뉴에서 '(x86)'이
  붙지 않은 Windows PowerShell을 열어 다시 설치해 봐야 한다.
status: verified
evidence: policy
confidence: 0.94
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2026-12-31'
  quote: The x86 entry runs as a 32-bit process and triggers this error even on a
    64-bit machine.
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
- 윈도우
- 설치
- PowerShell
verified_by: 공식 출처
---
윈도우 시작 메뉴에는 'Windows PowerShell'과 'Windows PowerShell (x86)'이 함께 있습니다. x86이 붙은 쪽은 32비트로 실행되기 때문에 64비트 PC에서도 'Claude Code does not support 32-bit Windows' 오류가 납니다. 오류가 난 창에 [Environment]::Is64BitOperatingSystem을 입력해 True가 나오면 PC에는 문제가 없으니, 창을 닫고 x86이 없는 PowerShell에서 설치 명령을 다시 실행하세요. False가 나오면 32비트 윈도우이므로 그 상태로는 클로드 코드를 쓸 수 없습니다.
