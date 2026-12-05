---
id: ai-tools-1036
domain: ai-tools
claim: 주문·재고 CSV 비교 같은 업무 도구를 AI로 만들었다면 가상 데이터로 써 보며 오류를 찾게 해야 한다. 이때 점검 범위에 기준값이
  비거나 중복된 행, 파일을 바꿔 넣는 상황까지 넣어야 한다.
status: candidate
evidence: anecdote
confidence: 0.5
sources:
- url: https://www.gpters.org/vibe-coding/post/ai로-csv-비교-도구를-만들고-파일을-바꿀-때-생기는-불편을-고쳤습니다-mxaekgpt
  author: jh
  seen: '2026-12-06'
  quote: AI에 점검을 맡길 때 이런 애매한 입력이나 파일 교체 상황까지 포함하는 게 필요했습니다.
  source: 지피터스 GPTers
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- CSV
- 테스트
- 업무도구
- 코덱스
---
화자는 코덱스로 두 시점의 CSV를 주문번호 같은 기준 열로 비교하는 도구를 만든 뒤, 가상 데이터를 넣어 써 보며 불편하거나 오류 나는 부분을 찾아 달라고 했다. 그 과정에서 파일을 바꾸면 골라 둔 비교 기준이 초기화되는 문제가 드러나, 새 파일에도 같은 열이 있으면 선택을 유지하게 고쳤다. 파일이나 설정을 바꾸면 이전 결과와 다운로드도 초기화하게 해서, 조건을 바꾼 뒤 예전 결과를 잘못 저장하는 일을 막았다. 기준값이 비어 있거나 중복된 행은 짝을 확정할 수 없으므로 비교에서 빼고 따로 표시하게 했다. 실제 업무에서 시간이 얼마나 줄었는지는 아직 확인되지 않았다.
