---
id: law-basics-1151
domain: law-basics
claim: 민감한 고객정보에 접근할 수 있는 AI 에이전트가 외부 이메일이나 웹페이지를 읽고 외부로 통신까지 할 수 있으면, 숨겨진 악성 지시로
  개인정보가 유출될 위험이 크게 커지므로 권한을 줄여야 한다.
status: candidate
evidence: policy
confidence: 0.91
sources:
- url: https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12762
  author: 개인정보보호위원회
  seen: '2026-12-29'
  quote: 신뢰할 수 없는 외부 콘텐츠를 읽고 외부로 통신할 수 있는 경우 개인정보 침해 위험이 크게 확대될 수 있으므로
  source: 개인정보보호위원회
first_seen: '2026-12-29'
last_confirmed: '2026-12-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 프롬프트인젝션
- 개인정보유출
- 보안
---
이메일이나 웹페이지에 숨긴 악성 지시를 에이전트가 읽고 개인정보를 밖으로 보내게 만드는 공격을 간접 프롬프트 인젝션이라고 합니다. 개인정보보호위원회는 민감한 개인정보 접근, 신뢰할 수 없는 외부 콘텐츠 읽기, 외부 통신이 한꺼번에 가능한 경우 각별히 주의하라고 밝혔습니다. 예를 들어 받은 메일을 읽는 에이전트에 고객 명단 접근과 메일 발송 권한까지 함께 주는 구성을 점검해야 합니다. 세 가지 기능을 한 에이전트에 몰아주지 말고 나누거나, 외부 발송 전에 사람이 확인하게 하는 방법을 검토하세요. 개정된 「AI 프라이버시 리스크 관리모델」은 최소권한에 따른 권한 관리, 행위 추적, AI 레드티밍을 위험을 줄이는 방안으로 제시합니다.
