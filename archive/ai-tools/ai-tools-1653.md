---
id: ai-tools-1653
domain: ai-tools
claim: AI에게 여러 파일을 정리시킬 때는 문서 맨 위에 전체 건수와 실제로 연 파일 건수를 나란히 적게 하고, 못 연 파일은 목록으로 남기게
  해야 한다.
status: verified
evidence: observed
confidence: 0.85
sources:
- url: https://www.gpters.org/news/post/클로드-업무-자동화-사례-5개-첫-결과물에서-사람이-다시-고친-곳-myavk8zj
  author: 지피터스_강지인
  seen: '2027-01-01'
  quote: 본문 23건만 읽었고 첨부 PDF는 한 개도 열지 않았다
  source: 지피터스 GPTers
first_seen: '2027-01-01'
last_confirmed: '2027-01-01'
review_by: '2027-01-31'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 문서정리
- PDF
- 검수
- 프롬프트
- 클로드코드
verified_by: 실무자 실측(단일 출처)
---
AI가 자료를 일부만 읽고 만든 문서도 겉모습은 다 읽은 문서와 똑같아 보입니다. 지피터스 교육팀 사례에서는 12분 만에 정리 문서가 나왔지만, 나중에 물어보니 첨부 PDF는 한 개도 열지 않은 상태였습니다. PDF 22개를 다시 읽혀 대조하자 고칠 곳이 열 군데 넘게 나왔습니다. 요청할 때 '문서 맨 위에 전체 건수와 네가 실제로 연 파일 건수를 나란히 적고, 못 연 파일은 목록으로 적어 줘'라고 덧붙이세요. 두 숫자가 다르면 첨부 파일까지 열어 다시 정리하게 한 뒤에 사용합니다.
