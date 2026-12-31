---
id: ai-tools-1577
domain: ai-tools
claim: Homebrew나 WinGet으로 설치한 클로드 코드를 매번 직접 업데이트하기 번거롭다면, 환경변수 CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE를
  1로 설정해 업그레이드 명령을 자동으로 실행하게 할 수 있다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://code.claude.com/docs/en/setup
  author: Anthropic
  seen: '2026-12-31'
  quote: Claude Code then runs the upgrade in the background when a new version is
    available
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
- 업데이트
- Homebrew
- WinGet
verified_by: 공식 출처
---
Homebrew와 WinGet으로 설치한 클로드 코드는 기본으로 자동 업데이트되지 않지만, 이 환경변수를 1로 두면 새 버전이 나왔을 때 클로드 코드가 뒤에서 업그레이드를 실행하고 다시 시작하라고 알려 줍니다. 클로드 코드만 업그레이드하며 컴퓨터의 다른 프로그램은 건드리지 않습니다. 윈도우의 WinGet은 클로드 코드가 켜져 있으면 파일이 잠겨 실패할 수 있으니, 그때는 화면에 나온 명령을 직접 실행하세요. Homebrew는 업그레이드 뒤에도 예전 버전을 디스크에 남겨 두므로 가끔 brew cleanup으로 정리합니다. 리눅스의 apt·dnf·apk 설치는 이 설정을 써도 직접 업그레이드해야 합니다.
