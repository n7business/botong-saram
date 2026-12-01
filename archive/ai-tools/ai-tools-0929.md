---
id: ai-tools-0929
domain: ai-tools
claim: 본사나 관공서가 정해 준 한글(hwpx) 양식을 AI로 만든 도구로 채울 때는 문서를 처음부터 새로 만들지 말고, 받은 양식 파일을 통째로
  복사한 뒤 값이 들어갈 칸만 바꿔야 서식이 틀어지지 않는다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://yozm.wishket.com/magazine/detail/4060/
  author: 아이엠조차장
  seen: '2026-12-02'
  quote: 본사가 준 파일을 통째로 복사한 뒤, 값이 들어갈 자리만 바꾸기로 했다.
  source: 요즘IT
first_seen: '2026-12-02'
last_confirmed: '2026-12-02'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- hwpx
- 한글문서
- 보고서자동화
- 템플릿
---
hwpx 파일은 압축 파일이고, 안에는 본문과 글꼴·문단 모양·불릿 정의가 XML로 나뉘어 들어 있습니다. 화자는 처음에 표와 문단을 새로 짜서 문서를 만들었는데, 표의 가로 폭이 범위를 벗어났습니다. 같은 문서가 되려면 테두리·여백·글꼴·불릿까지 모두 다시 만들어야 한다는 것도 그때 알았습니다. 그래서 받은 양식을 복사하고 제목 1곳과 표의 값 셀 17곳, 모두 18곳만 바꾸는 방식으로 바꿨습니다. 헤더·표 구조·셀 병합은 건드리지 않았고, 새 문단에는 양식에 이미 있는 문단 모양 번호를 가져다 썼습니다. 이렇게 다섯 주 연속 제출하는 동안 서식은 한 번도 틀어지지 않았습니다.
