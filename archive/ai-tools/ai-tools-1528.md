---
id: ai-tools-1528
domain: ai-tools
claim: 리모트 컨트롤로 휴대폰에서 클로드 코드에 사진을 보내면 내 컴퓨터의 ~/.claude/uploads/ 폴더에도 저장되므로, 고객 정보가
  찍힌 사진을 보냈다면 이 폴더까지 확인해야 한다.
status: verified
evidence: policy
confidence: 0.85
sources:
- url: https://code.claude.com/docs/en/mobile
  author: Anthropic
  seen: '2026-12-30'
  quote: Claude Code also saves each photo under `~/.claude/uploads/`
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
- 클로드코드
- 모바일
- 개인정보
- 리모트컨트롤
verified_by: 공식 출처
---
리모트 컨트롤로 연결한 세션에 휴대폰에서 사진을 첨부하면, 클로드 코드가 사진을 읽는 데 그치지 않고 컴퓨터의 ~/.claude/uploads/ 폴더에 파일로 저장합니다. 사진이 아닌 첨부 파일도 컴퓨터로 내려받습니다. 신분증·계약서·주문서처럼 개인정보가 보이는 사진은 되도록 가린 뒤 보내세요. 이미 보냈다면 작업이 끝난 뒤 이 폴더를 열어 필요 없는 사진이 남아 있는지 확인하세요. 여러 사람이 함께 쓰는 컴퓨터라면 특히 주의해야 합니다.
