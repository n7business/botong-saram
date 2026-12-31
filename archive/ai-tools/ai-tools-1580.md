---
id: ai-tools-1580
domain: ai-tools
claim: 클로드 코드가 웹페이지를 읽고 '그런 내용은 없다'고 답해도 그대로 믿지 말고, 무엇을 찾을지 구체적으로 알려 주며 다시 읽게 해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://code.claude.com/docs/en/tools-reference
  author: Anthropic
  seen: '2026-12-31'
  quote: For most pages, Claude doesn't see the full text.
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
- WebFetch
- 웹검색
- 검수
verified_by: 공식 출처
---
클로드 코드의 웹 읽기 도구(WebFetch)를 쓰면 클로드는 대부분의 페이지에서 전문을 직접 보지 않습니다. 페이지에 질문을 던지면 별도의 모델이 읽고 답을 돌려주는 방식이라, 묻지 않은 내용은 답에서 빠질 수 있습니다. 공고문이나 약관을 확인할 때는 '신청 마감일과 제외 대상을 찾아 줘'처럼 찾을 항목을 적어 다시 시키세요. 원문 그대로 필요하면 curl로 페이지를 받아 달라고 하면 됩니다. 긴 페이지의 끝부분이 빠졌다면 다음 부분을 이어서 읽어 달라고 하세요. 한 번 읽은 페이지는 15분 동안 저장본을 다시 쓰므로, 방금 바뀐 내용은 반영되지 않을 수 있습니다.
