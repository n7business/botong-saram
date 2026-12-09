---
id: ai-tools-1145
domain: ai-tools
claim: 안드로이드 앱을 Play 스토어에 낼 때는 앱의 기본 언어 리소스에 넣은 앱 이름을 스토어 기본 등록정보의 이름과 글자 그대로 맞춰야
  한다. 아이콘도 깨끗한 저장소에서 다시 빌드한 결과로 확인해야 '등록정보 불일치'로 거부되지 않는다.
status: candidate
evidence: anecdote
confidence: 0.75
sources:
- url: https://yozm.wishket.com/magazine/detail/4079/
  author: 개발자H
  seen: '2026-12-10'
  quote: 기본 리소스의 앱 이름은 기본 등록정보 언어의 이름과 글자 그대로 맞춥니다.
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
- 플레이스토어
- 앱출시
- 심사거부
- 안드로이드
- 클로드코드
---
화자의 앱은 스토어 등록 이름이 한국어였는데, 기본 리소스(values/strings.xml)의 이름은 영문이었습니다. 한국어가 아닌 심사 기기에서 영문 이름이 떠서 '혼동을 야기하는 주장 정책 위반'으로 거부됐습니다. 화자의 한국어 폰에서는 이름이 제대로 보였기 때문에 미리 알아채지 못했습니다. 클로드 코드로 만든 아이콘도 화자의 컴퓨터에만 있고 저장소에는 커밋되지 않아, 다시 빌드하자 기본 플레이스홀더 아이콘이 들어갔습니다. 제출 전에는 기기 언어를 바꿔 이름을 확인하고, 깨끗한 저장소에서 새로 빌드한 파일로 이름과 아이콘을 점검하세요.
