---
id: ai-tools-1605
domain: ai-tools
claim: 클로드 코드의 대화 기록은 암호화되지 않은 채 내 컴퓨터에 저장되므로, 비밀번호가 든 .env 파일이나 고객 정보를 읽혔다면 그 값이
  기록 파일에 그대로 남아 있다고 보고 관리해야 한다.
status: candidate
evidence: consensus
confidence: 0.8
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-삭제-하나만-지우는-법과-30일-자동-삭제-기간-바꾸기-my9qb10q
  author: 지피터스_강지인
  seen: '2026-12-31'
  quote: 공식 문서는 대화 기록이 암호화되지 않은 채로 저장된다 고 밝힙니다.
  source: 지피터스 GPTers
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 개인정보
- 비밀번호
- 보안
---
클로드 코드는 주고받은 메시지와 실행한 명령, 그 결과를 ~/.claude/projects/ 아래 .jsonl 파일로 계속 저장합니다. 공식 문서는 이 기록이 암호화되지 않는다고 밝히고 있어, 클로드가 읽은 .env 값이나 명령 결과에 찍힌 비밀번호도 그대로 남습니다. '.env나 비밀번호라는 말이 나온 세션만 골라 줘. 지우지는 마'라고 시켜 해당 세션을 먼저 찾아보세요. 직원과 함께 쓴다면 이런 세션을 발견했을 때 누가 기록을 지우고 비밀번호를 바꿀지 미리 정해 두세요.
