---
id: ai-tools-1614
domain: ai-tools
claim: '클로드 코드 로그인 코드를 붙여 넣었는데 ''That doesn''t look like the full code''가 뜨면, 가운데
  # 기호까지 포함해 코드 전체를 다시 복사해 넣어야 한다.'
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-01'
  quote: copy the whole login code from the browser, including the `#` in the middle,
    and paste it again.
  source: Claude Code 공식 문서
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 로그인
- 오류해결
verified_by: 공식 출처
---
브라우저에 나온 로그인 코드는 중간에 # 기호가 들어 있어 일부만 복사되기 쉽습니다. # 앞뒤를 모두 포함해 전체를 다시 복사한 뒤 붙여 넣으세요. 'OAuth error: Invalid code'가 나오면 코드가 만료됐거나 잘린 것이므로 Enter를 눌러 다시 시도하고, 브라우저가 열리면 바로 로그인을 마치세요. 브라우저가 자동으로 열리지 않으면 로그인 화면에서 c를 눌러 주소를 복사해 직접 열면 됩니다. 붙여넣기 자체가 안 되면 마우스 오른쪽 클릭이나 Shift+Insert를 써 보고, 그래도 안 되면 claude auth login 명령으로 로그인하세요.
