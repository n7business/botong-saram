---
id: ai-tools-0925
domain: ai-tools
claim: AI로 만든 웹도구를 남에게 권하거나 공개하기 전에는 공격 요청 없이 소스와 응답 헤더만 보는 읽기 전용 보안 점검을 해야 한다. 관리자
  화면 입력값 이스케이프, 저장 API 요청 횟수 제한, CORS 전체 허용, 로그인 잠금이 동시 요청에도 버티는지를 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.gpters.org/vibe-coding/post/커미션-작가용-계산기를-혼자-만들면서-ios-사파리무료-한도수수료-검산에-세-번-넘어진-기록-mx2zi9zg
  author: 냥손
  seen: '2026-12-01'
  quote: 제가 만든 화면이 제 관리자 권한을 넘겨주는 문이었던 셈입니다.
  source: 지피터스 GPTers
first_seen: '2026-12-01'
last_confirmed: '2026-12-01'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 바이브코딩
- 보안점검
- 관리자
- 레이트리밋
---
화자가 배포본을 읽기 전용으로 점검해 보니 관리자 화면에 구멍이 있었습니다. 외부에서 보낸 유입 경로 값을 그대로 화면에 넣고 있어서, 관리자가 화면을 여는 순간 심어 둔 스크립트가 관리자 토큰을 훔쳐 갈 수 있었습니다. 저장 API에는 요청 횟수 제한이 없어서, 누군가 요청을 대량으로 보내면 무료 한도가 바닥나 정상 사용자의 저장이 실패할 수 있었습니다. CORS가 '*'(전체 허용)로 열려 있었고, 로그인 5회 잠금은 동시 요청 20건을 보내자 전부 통과했습니다. AI에게 이 항목들을 하나씩 점검하고 고치게 하세요. 고친 뒤에는 실제로 막히는지 숫자로 확인해야 합니다. 화자 사례에서는 동시 20건 중 4건만 통과하고 16건이 막혔습니다.
