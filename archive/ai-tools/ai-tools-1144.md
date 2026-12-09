---
id: ai-tools-1144
domain: ai-tools
claim: 앱을 토스 미니앱으로 출시할 때는 테스트용 광고 ID를 실제로 쓰지 않더라도 출시 파일 안에 그 문자열이 남아 있으면 심사에서 반려되므로,
  제출 전에 출시 파일 안의 테스트 ID 문자열이 0건인지 세어 봐야 한다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://yozm.wishket.com/magazine/detail/4079/
  author: 개발자H
  seen: '2026-12-10'
  quote: 심사에서는 쓰이는지와 상관없이 번들에 그 문자열이 있는지를 검사했습니다.
  source: 요즘IT
first_seen: '2026-12-10'
last_confirmed: '2026-12-10'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 토스미니앱
- 앱인토스
- 심사반려
- 클로드코드
- 출시점검
---
화자는 클로드 코드가 만든 '실제 광고 ID가 없으면 테스트 ID를 쓴다'는 대체값 코드 때문에 반려됐습니다. 실제 ID로 빌드해서 테스트 ID는 쓰이지 않았지만, 빌드 도구가 쓰이지 않는 테스트 ID 문자열을 지우지 않고 남겨 두었습니다. 심사는 그 값이 쓰이는지와 상관없이 문자열이 들어 있는지만 검사했습니다. 해결책은 대체값 코드를 지우고, 실제 ID가 비어 있으면 빌드 단계에서 바로 알 수 있게 바꾸는 것입니다. 테스트용 식별자, 목업 주소, 디버그 설정도 출시 파일에 들어 있는지 함께 세어 보는 것이 안전합니다.
