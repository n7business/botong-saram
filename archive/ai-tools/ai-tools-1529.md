---
id: ai-tools-1529
domain: ai-tools
claim: 클로드 코드에 오래 걸리는 일을 맡기고 자리를 비울 때는 리모트 컨트롤을 켜고 '끝나면 알려 줘'라고 함께 적어 두면 휴대폰 알림으로
  완료 여부를 받을 수 있다.
status: verified
evidence: policy
confidence: 0.88
sources:
- url: https://code.claude.com/docs/en/mobile
  author: Anthropic
  seen: '2026-12-30'
  quote: You can also ask for one in your prompt, such as `notify me when the tests
    finish`.
  source: Claude Code 공식 문서
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: '2027-01-29'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- 모바일
- 푸시알림
- 리모트컨트롤
verified_by: 공식 출처
---
리모트 컨트롤이 켜져 있으면 긴 작업이 끝났을 때나 내 결정이 필요할 때 클로드가 휴대폰으로 푸시 알림을 보낼 수 있습니다. '테스트가 끝나면 알려 줘'처럼 요청 문장에 직접 적어도 됩니다. 휴대폰에는 클로드 앱을 설치하고 클로드 코드와 같은 claude.ai 계정으로 로그인해야 합니다. 알림이 오지 않으면 클로드 코드의 /config에서 푸시 알림 관련 설정 두 가지를 확인하세요.
