---
id: ai-tools-1473
domain: ai-tools
claim: skills.sh에서 받은 스킬이 제이프로그의 악성 출처 목록에 있고 윈도에서 썼다면, 그 컴퓨터가 아닌 다른 기기에서 비밀번호를 바꾸고
  로그인된 세션을 끊은 뒤 API 키를 새로 발급해야 한다.
status: candidate
evidence: policy
confidence: 0.85
sources:
- url: https://yozm.wishket.com/magazine/detail/4129/
  author: 요즘 프로덕트 메이커
  seen: '2026-12-26'
  quote: 다른 기기에서 비밀번호를 바꾸고, 로그인된 세션을 끊고, API 키를 새로 발급하라고 안내합니다.
  source: 요즘IT
first_seen: '2026-12-26'
last_confirmed: '2026-12-26'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 보안
- 악성코드
- 비밀번호
- API 키
- 사고 대응
---
먼저 버셀 보안 공지에 있는 제이프로그의 악성 출처 목록과 내 스킬 설치 기록을 대조하세요. 윈도에서 실행된 악성 스킬은 크롬·파이어폭스에 저장된 비밀번호와 로그인 정보, 암호화폐 지갑, 클립보드 내용, 화면 캡처까지 가져갔습니다. 목록에 있는 스킬을 윈도에서 썼다면 감염됐을 수 있다고 보고 움직여야 합니다. 감염된 컴퓨터에서 비밀번호를 바꾸면 새 비밀번호도 새어 나갈 수 있으니 다른 기기를 쓰세요. 맥과 리눅스에서도 컴퓨터 이름과 사용자 이름 같은 기기 정보를 보내는 변종이 나왔으므로 설치 기록은 똑같이 확인해야 합니다. 새 변종이 계속 나오고 있어 목록은 최신본으로 다시 보는 것이 좋습니다.
