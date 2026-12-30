---
id: ai-tools-1535
domain: ai-tools
claim: 클로드 코드에서 커넥터로 파일을 보내는 것을 한 번 승인하면 그 커넥터에는 다음 파일부터 묻지 않고 전송될 수 있으므로, 고객 자료가
  있는 폴더에서는 첫 승인 전에 어디로 보내는지 확인해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/mcp
  author: Anthropic
  seen: '2026-12-30'
  quote: Any other file you send can go without a prompt, as your permission mode
    and rules allow.
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 커넥터
- 파일전송
- 개인정보
- 권한
verified_by: 공식 출처
---
클로드 코드는 내 컴퓨터의 파일을 업무 티켓 같은 외부 서비스에 커넥터로 첨부할 수 있습니다. 확인창은 커넥터마다 첫 파일을 보낼 때 뜨고, 그 뒤에는 권한 모드와 규칙이 허용하면 묻지 않고 보낼 수 있습니다. 같은 컴퓨터에서 나중에 연 세션도 마찬가지입니다. 구글 드라이브·지메일·마이크로소프트 365는 이 첫 확인 대상에서도 빠져 있습니다. 고객 정보가 든 폴더에서 작업한다면 쓰지 않는 커넥터는 /mcp에서 꺼 두세요. 팀·엔터프라이즈 요금제는 소유자가 파일 전송 설정을 켜야 쓸 수 있지만, 이 설정으로 위 세 서비스의 업로드까지 막을 수는 없습니다.
