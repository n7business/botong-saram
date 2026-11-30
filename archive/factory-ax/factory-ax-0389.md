---
id: factory-ax-0389
domain: factory-ax
claim: MCP 서버를 연결하거나 API 키로 AI 에이전트를 쓰는 사업자는 MCP 구성 파일과 API 키를 PC에 평문으로 두지 말고 따로 보호해야
  한다. 정보 탈취형 악성코드가 바로 이 정보를 노린 사례가 확인됐다.
status: candidate
evidence: observed
confidence: 0.7
sources:
- url: https://www.kidd.co.kr/news/248306
  author: 산업일보 임지원 기자(카스퍼스키 시큐리티 블리틴 인용)
  seen: '2026-11-30'
  quote: 정보 탈취형 악성코드가 모델 컨텍스트 프로토콜(MCP) 서버 구성 정보와 AI 에이전트의 응용프로그램 인터페이스(API) 키를 노리는
    사례도 확인
  source: 산업일보
first_seen: '2026-11-30'
last_confirmed: '2026-11-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- MCP
- API키
- 자격증명
- AI에이전트
- 보안
---
AI 에이전트에 연결한 MCP 서버의 구성 정보와 API 키는 이제 악성코드가 직접 노리는 대상입니다. 카스퍼스키는 정보 탈취형 악성코드가 MCP 서버 구성 정보와 AI 에이전트 API 키를 노린 사례를 확인했습니다. 키를 설정 파일에 그대로 적어 두지 말고 비밀번호 관리 도구 같은 안전한 저장소에 보관하세요. 키마다 권한과 사용 한도를 최소로 잡아 두고, 유출이 의심되면 바로 폐기하고 다시 발급해야 합니다. 클라우드 토큰과 서비스 계정 자격 증명도 계속 탈취 대상이 될 것으로 전망됩니다.
