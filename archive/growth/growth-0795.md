---
id: growth-0795
domain: growth
claim: AI가 사이트 수정을 '다 됐다'고 해도 그대로 믿지 말고, 배포한 뒤 처음 방문한 고객의 조건으로 사이트를 열어 깨진 곳을 숫자로 세어
  확인해야 한다. 만차이드 대표는 이렇게 확인해 사진 34장 중 9장이 깨져 있는 것을 찾았고, 서버 설정을 고친 뒤 깨진 사진이 0장이 된 것까지
  확인했다고 전한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.tosspayments.com/blog/articles/55827?from=main
  author: 만차이드 대표 (토스페이먼츠 창업 인터뷰)
  seen: '2026-12-08'
  quote: 사진 34장 중 9장이 깨져 있었어요.
  source: 토스페이먼츠피드
- url: https://www.tosspayments.com/blog/articles/55827?from=main
  author: 만차이드 대표 (토스페이먼츠 창업 인터뷰)
  seen: '2026-12-08'
  quote: 화면 캡처를 전달하고 수정할 범위와 건드리면 안 되는 부분을 명확하게 정해 줘요.
  source: 토스페이먼츠피드
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- AI검수
- 배포
- 자사몰
- 품질확인
---
AI에게 수정을 맡길 때는 '다시 해'라고만 하지 말고 다음처럼 구체적으로 지시하세요. 화면 캡처를 함께 보내고, 고칠 범위와 건드리면 안 되는 부분(예: 사진 원본)을 정해 줍니다. 같은 실수가 반복되면 '배포는 내가 요청할 때만 한다' 같은 규칙으로 문서에 남겨 AI가 매번 참고하게 합니다. 수정한 뒤에는 처음 방문한 고객과 같은 조건으로 사이트를 열어 결과를 숫자로 확인합니다. 만차이드 대표의 사례에서 상세페이지 사진이 계속 왜곡되어 보였던 데는 두 가지 이유가 있었습니다. 초광각 사진의 구석을 확대해 쓴 탓도 있었고, 파일 이름이 같아 브라우저가 예전 이미지를 계속 보여 준 탓도 있었습니다.
