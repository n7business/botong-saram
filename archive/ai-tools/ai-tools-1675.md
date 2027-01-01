---
id: ai-tools-1675
domain: ai-tools
claim: 클로드 코드를 npm으로 설치했다면 sudo를 붙여 설치하거나 npm update -g로 올리지 말고, npm install -g @anthropic-ai/claude-code@latest로
  업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.84
sources:
- url: https://code.claude.com/docs/en/setup
  author: Anthropic
  seen: '2027-01-02'
  quote: Avoid `npm update -g`, which respects the semver range from the original
    install
  source: Claude Code 공식 문서
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-02-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- npm
- 업데이트
- 보안
verified_by: 공식 출처
---
sudo를 붙여 설치하면 권한 문제와 보안 위험이 생길 수 있고, 클로드 코드가 스스로 업데이트하지도 못합니다. npm update -g는 처음 설치할 때의 버전 범위를 따르기 때문에 최신판으로 올라가지 않을 수 있습니다. 업데이트할 때는 npm install -g @anthropic-ai/claude-code@latest를 실행하세요. 끝나면 claude --version으로 버전을 확인합니다. 권한 오류가 계속 나면 sudo를 붙이지 말고 공식 설치 명령(네이티브 설치)으로 바꾸는 것이 좋습니다.
