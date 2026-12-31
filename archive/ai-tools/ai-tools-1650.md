---
id: ai-tools-1650
domain: ai-tools
claim: AI에게 고객 메시지 발송을 맡길 때는 화면의 받는 사람이 승인 목록과 정확히 같다고 확인되지 않으면 보내지 말고 멈추게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://www.gpters.org/automation/post/영업-자동화를-실제-채널에서-처음-돌린-날-ai가-보내기-직전에-두-번-멈췄어요-myb2edb9
  author: 광밤
  seen: '2027-01-01'
  quote: 받는 사람이 승인 목록과 정확히 같다고 확인되지 않으면 보내지 말고 창을 닫아.
  source: 지피터스 GPTers
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 영업자동화
- 메시지발송
- 오발송방지
- 클로드코드
---
발송 자동화를 만들 때 '받는 사람이 승인 목록과 정확히 같다고 확인되지 않으면 보내지 말고 창을 닫아'라는 규칙을 처음부터 적어 두세요. 이름만 보지 말고 회사까지 함께 대조하게 하는 편이 안전합니다. 닫은 건은 '보내지 않음'으로 기록하고 원인을 찾아 고친 뒤 다시 시도하게 합니다. 지피터스의 한 운영자는 이 규칙 덕분에 첫 발송에서 AI가 보내기 직전에 두 번 멈췄고, 엉뚱한 사람에게 간 메시지는 0건이었다고 밝혔습니다. 로그인, 경고 화면, 새 대상이나 새 문구 승인이 필요할 때만 사람을 부르게 하면 손이 덜 갑니다.
