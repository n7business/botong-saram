---
id: factory-ax-0488
domain: factory-ax
claim: 클라우드 저장소를 AI 툴에 연결하는 사업자는 폴더별로 AI 접근을 막을 수 있다고 보지 말아야 한다. 민감한 폴더는 그 폴더의 권한과
  공유 설정을 직접 점검하고, 가장 민감한 자료는 AI가 접근할 수 없는 종단간 암호화 폴더에 따로 두어야 한다.
status: candidate
evidence: policy
confidence: 0.65
sources:
- url: https://www.hellot.net/news/article.html?no=116941
  author: 구서경 기자(유키 카미 드롭박스 APJ 테크니컬 솔루션 총괄 인터뷰)
  seen: '2026-12-08'
  quote: 현재 드롭박스의 AI 연동 제어는 폴더가 아닌 앱 단위로 이뤄진다.
  source: 헬로티
first_seen: '2026-12-08'
last_confirmed: '2026-12-08'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI보안
- 드롭박스
- 종단간암호화
- 접근권한
---
드롭박스의 경우 AI 연동을 제어하는 단위는 폴더가 아니라 앱입니다. 앱 하나를 허용하면 폴더마다 따로 막을 수 없습니다. 연동된 AI는 사용자가 이미 가진 권한 안에서만 움직이므로, 민감한 자료를 AI에서 떼어 두려면 그 자료의 권한과 공유 설정부터 정리해야 합니다. 가장 민감한 데이터는 종단간 암호화 폴더에 넣어 AI가 아예 접근하지 못하게 하고, 나머지 업무 자료만 기존 권한 아래에서 AI로 활용하는 두 단계 방식을 권합니다. 다른 저장소 서비스를 쓴다면 AI 연동 제어가 어떤 단위로 되는지 먼저 확인하세요.
