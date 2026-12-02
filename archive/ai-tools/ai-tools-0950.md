---
id: ai-tools-0950
domain: ai-tools
claim: AI 에이전트에게 한글(hwp) 서류를 읽힐 때는 표까지 읽는 도구를 써야 한다. 화자 시험에서는 오픈소스 rhwp가 표 칸 수를 기존
  변환 도구와 똑같이 읽으면서 속도는 10~170배 빨랐다. 다만 밖으로 내는 PDF는 한글 프로그램으로 만들어야 한다.
status: verified
evidence: observed
confidence: 0.6
sources:
- url: https://yozm.wishket.com/magazine/detail/4056/
  author: 새벽세시
  seen: '2026-12-03'
  quote: 서식은 대부분 표라서, 표를 못 읽으면 문서를 못 읽는 것과 같습니다.
  source: 요즘IT
first_seen: '2026-12-03'
last_confirmed: '2026-12-03'
review_by: '2027-01-02'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 한글hwp
- rhwp
- 표추출
- PDF변환
- 도장
verified_by: 실무자 실측(단일 출처)
---
파일에 저장된 미리보기 글자는 앞부분 900자 정도만 들어 있었다. 본문만 읽는 도구는 표를 통째로 빠뜨려서, 재직증명서를 읽혔더니 3자만 나왔다. 서식은 대부분 표로 되어 있으므로 표를 못 읽으면 문서를 못 읽는 것과 같다. rhwp는 한글 파일 7건에서 표 칸 수가 기존 도구와 같았고, 가장 차이가 큰 파일은 69초에서 0.4초로 줄었다. 하지만 rhwp로 만든 PDF는 배치를 비교한 43건 가운데 36건만 맞았고, 네모 칸 같은 기호가 사라지기도 했다. 한글에서 PDF로 저장하면 도장 그림이 96dpi로 줄어 흐려지므로, 도장이 찍힌 서류는 미리보기로 확인한 뒤에 내보내야 한다.
