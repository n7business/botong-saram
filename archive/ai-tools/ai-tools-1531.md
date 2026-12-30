---
id: ai-tools-1531
domain: ai-tools
claim: 리눅스용 클로드 데스크톱 앱은 스스로 업데이트되지 않으므로, 앤트로픽의 apt 저장소를 등록해 설치하고 시스템 업데이트를 정기적으로 실행해야
  한다.
status: verified
evidence: policy
confidence: 0.92
sources:
- url: https://code.claude.com/docs/en/desktop-linux
  author: Anthropic
  seen: '2026-12-30'
  quote: The desktop app doesn't update itself on Linux.
  source: Claude Code 공식 문서
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드데스크톱
- 리눅스
- 업데이트
- 설치
verified_by: 공식 출처
---
리눅스에서는 클로드 데스크톱 앱이 스스로 새 버전을 받지 않고, 시스템의 패키지 업데이트를 통해서만 갱신됩니다. 앤트로픽의 apt 저장소를 등록해 설치한 뒤 'sudo apt update && sudo apt upgrade'를 정기적으로 실행하세요. 우분투의 그래픽 업데이트 프로그램으로도 새 버전을 받을 수 있습니다. 저장소 등록을 일부러 끄고 .deb 파일만 설치했다면 새 버전이 오지 않으므로, 파일을 다시 내려받아 설치해야 합니다.
