---
id: factory-ax-0594
domain: factory-ax
claim: 장비 제어 PC나 생산 시스템을 백업 이미지로 복구하는 제조 사업자는 몇 년 전 초기 이미지로 되돌리지 말아야 한다. 최신 보안 업데이트를
  적용하고 검증한 직후 새 백업 이미지를 만들어 네트워크와 분리된 저장소에 보관해야 한다.
status: candidate
evidence: consensus
confidence: 0.55
sources:
- url: https://www.hellot.net/news/article.html?no=117125
  author: 김진희(헬로티)
  seen: '2026-12-14'
  quote: 최신 보안 업데이트가 적용되고 검증된 직후 신선한 백업 이미지를 생성하고
  source: 헬로티
first_seen: '2026-12-14'
last_confirmed: '2026-12-14'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 백업
- 복구
- OT보안
- 에어갭
---
오래된 이미지로 되돌리면 이미 패치한 보안 취약점까지 함께 되살아납니다. 보안 업데이트를 적용하고 정상 작동을 확인할 때마다 새 이미지를 떠 두는 습관이 필요합니다. 백업은 랜섬웨어 등에 함께 감염되지 않도록 평소에는 공장 네트워크와 분리된 외장 저장소 등에 둡니다. 이 권고는 백업·복구 솔루션 업체(마크리움) 경영진의 의견이라는 점을 감안하세요.
