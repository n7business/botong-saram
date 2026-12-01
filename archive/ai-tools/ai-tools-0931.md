---
id: ai-tools-0931
domain: ai-tools
claim: 한글(hwpx) 표의 여러 셀에 같은 자동 번호 문단 모양을 도구로 재사용하면 번호가 셀마다 1부터 시작하지 않고 앞 셀에서 이어지므로,
  번호를 글자로 직접 넣어야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4060/
  author: 아이엠조차장
  seen: '2026-12-02'
  quote: 자동 번호를 쓰지 않고 번호를 글자로 넣는다.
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
- 자동번호
- 함정
---
원래 양식은 자동 번호를 쓰는 셀마다 번호 정의를 따로 갖고 있습니다. 그런데 도구가 여러 셀에 같은 정의를 쓰면 한글은 그 셀들을 하나의 목록으로 처리합니다. 그래서 첫 셀이 1~3으로 끝나면 다음 셀은 4부터 시작합니다. 가장 간단한 해결책은 자동 번호를 쓰지 않고 원고에 '1.'처럼 번호를 글자로 적어 넣는 것입니다. 화면에 보이는 결과는 같고, 양식의 헤더 파일을 고칠 필요도 없습니다. 한글에서 손으로 채울 때는 생기지 않던 문제이므로, 도구로 만든 파일은 한글에서 한 번 열어 번호를 확인해야 합니다.
