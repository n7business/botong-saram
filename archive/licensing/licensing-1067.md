---
id: licensing-1067
domain: licensing
claim: 중소벤처24의 증명(확인)서 정보 API는 기업회원만 신청할 수 있고 인증키도 검토를 거쳐 제공되므로, 이를 자기 서비스에 연동하려는
  사업자는 개발 일정을 확정하기 전에 기업회원으로 인증키부터 신청해야 합니다.
status: candidate
evidence: policy
confidence: 0.75
sources:
- url: https://portal.smes.go.kr/home/cs/opndata/UI_USR_L_210
  author: 중소벤처24 (중소벤처기업부)
  seen: '2026-12-31'
  quote: 다만, 해당 인증키는 신청 및 가능여부를 판단하여 제공하고 있습니다.
  source: 중소벤처24
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 중소벤처24
- OpenAPI
- 인증키
- 플랫폼사업자
---
중소벤처24는 이노비즈·벤처기업·메인비즈확인서 정보를 조회하는 API를 제공하며, 이 API는 기업회원만 신청할 수 있습니다. 인증키는 신청하면 자동으로 나오는 것이 아니라 가능 여부를 판단해 제공되고, 승인 과정에서 기관과 담당자를 확인합니다. 배포 대상은 원칙적으로 중소벤처기업부 유관기관 시스템이나 이에 준하는 중소기업 지원 사이트입니다. 증명(확인)서의 경우 서비스를 제공하려는 플랫폼 사업자도 검토를 거쳐 받을 수 있습니다. 승인되지 않을 수 있으므로 고객과 연동 기능을 약속하기 전에 운영팀(044-300-0990)에 대상 여부를 먼저 문의하세요.
