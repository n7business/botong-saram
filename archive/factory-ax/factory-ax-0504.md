---
id: factory-ax-0504
domain: factory-ax
claim: PLC 코드 생성처럼 공장 시스템을 다루는 AI 에이전트를 들이려는 제조 사업자는 에이전트를 격리된 환경에서 돌리고, 기본은 모든 접근을
  막은 채 승인된 작업에 필요한 파일·네트워크·인증 정보·시스템 권한만 열어 주며, 막힌 접근 시도는 기록으로 남기는지 공급사에 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.5
sources:
- url: https://www.hellot.net/news/article.html?no=117004
  author: 헬로티 임근난 기자
  seen: '2026-12-09'
  quote: 승인된 작업에 필요한 권한만 허용하며, 승인되지 않은 접근 시도는 차단하고 기록하도록 구성했다.
  source: 헬로티
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 접근권한
- 기본거부
- 엣지AI
- PLC
- 보안
- 온프레미스
---
공장 데이터와 제어 코드를 다루는 AI 에이전트는 필요한 것보다 넓은 권한을 받으면 설비 시스템이나 인증 정보에 잘못 손댈 수 있습니다. 그래서 모든 접근을 기본으로 막아 두고, 승인된 작업에 필요한 권한만 따로 여는 '기본 거부' 방식으로 운영하는 편이 안전합니다. 에이전트가 승인되지 않은 파일·네트워크·시스템에 접근하려 하면 막는 데서 끝내지 말고 그 시도를 기록해 두어야 나중에 무슨 일이 있었는지 확인할 수 있습니다. 공장 데이터나 자체 코드를 밖으로 내보내기 싫다면, 클라우드 연결 없이 현장의 산업용 PC 같은 엣지 기기에서 돌아가는 방식인지도 함께 물어보십시오. 이 내용은 로크웰 오토메이션과 엔비디아의 시연 사례에서 나온 것이므로, 실제 제품을 고를 때는 우리 설비 환경에서 따로 확인해야 합니다.
