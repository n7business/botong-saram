---
id: ai-tools-1104
domain: ai-tools
claim: AI 아바타 클립과 따로 만든 음성을 편집기에서 합칠 때 입 모양과 소리를 완전히 맞출 수 없다면, 남는 차이는 소리가 입보다 늦게 나오는
  쪽으로 둬야 한다. 사람은 소리가 약 0.045초만 앞서도 어긋남을 알아채지만, 소리가 늦을 때는 약 0.125초까지 잘 모른다.
status: verified
evidence: observed
confidence: 0.7
sources:
- url: https://yozm.wishket.com/magazine/detail/4078/
  author: 하치
  seen: '2026-12-09'
  quote: 반대로 소리가 늦을 때는 약 125ms (0.125초) 까지 잘 모릅니다.
  source: 요즘IT
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 립싱크
- 영상편집
- ITU BT.1359
- AI아바타
- 싱크
verified_by: 실무자 실측(단일 출처)
---
국제전기통신연합(ITU) 방송 권고 BT.1359에 따르면 사람은 평균적으로 소리가 영상보다 약 0.045초 앞서면 어긋남을 알아채기 시작합니다. 소리가 약 0.09초 앞서면 받아들이기 어려워집니다. 반대로 소리가 늦을 때는 약 0.125초까지 잘 알아채지 못합니다. 사례에서는 클립을 눈대중으로 놓아 0.47초가 어긋났습니다. 파형을 비교해 클립 위치를 다시 잡은 뒤 아바타 클립을 2프레임 앞으로 당겨, 소리가 최대 약 0.1초 늦게 나오게 맞췄습니다. 그러자 리허설에서 입 모양을 지적한 사람이 없었습니다. 무료 생성 횟수가 정해진 도구라면 클립을 다시 만들기 전에 편집기에 놓은 위치부터 확인해야 횟수를 날리지 않습니다.
